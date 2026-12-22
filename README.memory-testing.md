# Memory testing playbook

Reusable, non-destructive memory verification procedures distilled from the
`aapcontroller1.savage.test` / `opti.lan` bit-flip investigation. Use on any Linux
host or KVM guest when you suspect RAM corruption (checksum mismatches, single-bit
flips, intermittent `stress-ng` failures).

## What these tests do

`stress-ng --vm … --verify` allocates a chunk of RAM, writes known patterns,
re-reads them, and reports bit errors. It does **not** write disks.

| Layer | What you learn |
|---|---|
| **Guest `stress-ng`** | RAM visible inside a VM (backed by host memory on KVM) |
| **Host `stress-ng`** | Physical host RAM (or hypervisor OS RAM) |
| **tmpfs overwrite** | Whether corruption happens on RAM-backed storage vs block device |
| **Different-host control** | Whether one machine is uniquely bad |

**Limits:**

- No ECC on the host means errors may be intermittent and unlogged in kernel/MCE.
- A **PASS** does not prove RAM is perfect forever; a **FAIL** is a strong signal.
- Guest PASS does not clear the hypervisor host — test both when VMs are involved.
- `memtester` is not in RHEL 10 AppStream; use `stress-ng` on RHEL 10+.

## Before you start

Record baseline on the target host:

```bash
hostname
date -u -Iseconds
free -h
grep -E 'MemTotal|MemAvailable' /proc/meminfo
uname -r
# KVM guest:
systemd-detect-virt 2>/dev/null || true
# KVM host:
sudo virsh list --all 2>/dev/null || true
# ECC (informational):
dmesg 2>/dev/null | grep -i edac | tail -5 || true
sudo journalctl -k --since "-7d" --no-pager 2>/dev/null \
  | grep -iE 'MCE|EDAC|Hardware Error|Machine Check' | tail -20 || true
```

Create a log directory and tee output:

```bash
LOGDIR="${LOGDIR:-/var/tmp/memtest-$(hostname -s)-$(date -u +%Y%m%dT%H%M%SZ)}"
mkdir -p "$LOGDIR"
exec > >(tee -a "$LOGDIR/run.log") 2>&1
echo "LOGDIR=$LOGDIR"
```

## Install `stress-ng`

### Standard RHEL / Fedora (mutable root)

```bash
sudo dnf install -y stress-ng
stress-ng --version
```

### RHEL 10 note

`memtester` is not packaged in RHEL 10 repos. Use `stress-ng` only.

### bootc / image-mode host (e.g. `opti.lan`)

Do not install packages on the immutable host OS. Use a dedicated **toolbox**
container named `memtest` (Fedora 44) created once as root.

#### One-time setup — create `memtest` toolbox (as root)

Run on the bootc host as root (or via `sudo`):

```bash
# Runtime dir may be missing after reboot
sudo mkdir -p /run/toolbox

# Create toolbox from Fedora 44 image (skip if memtest already exists)
sudo toolbox list | grep -qw memtest || \
  sudo toolbox create \
    --image registry.fedoraproject.org/fedora-toolbox:44 \
    memtest

# Install required packages inside the container (persists in container layer)
sudo toolbox run -c memtest -- bash -lc '
  dnf install -y stress-ng
  stress-ng --version
'

# Confirm
sudo toolbox list
sudo podman ps -a --filter name=memtest --format "{{.Names}} {{.Status}}"
```

To recreate from scratch (only if the container is broken):

```bash
sudo podman rm -f memtest 2>/dev/null || true
sudo toolbox rm memtest 2>/dev/null || true
# Then run the create + install steps above again
```

#### Run tests via toolbox

`toolbox run` starts the container if needed — no separate `podman start` required.

```bash
sudo mkdir -p /run/toolbox   # may be missing after reboot on bootc
sudo toolbox run -c memtest -- stress-ng --version
```

Run all host `stress-ng` commands on bootc via:

```bash
sudo toolbox run -c memtest -- stress-ng …
```

## Size the test from free RAM

Read `MemAvailable` from `/proc/meminfo` or `free -h`.

| Situation | Suggested `--vm-bytes` | Duration |
|---|---|---|
| Plenty of free RAM (guests off, >20 GiB available) | `4G`, then optional `8G` | `15m` each |
| Moderate free RAM | `2G` | `10m`–`15m` |
| VM guest with other workloads | `2G` max | `10m` |
| KVM host with VMs running | ≤ half of MemAvailable minus ~2 GiB safety margin | `10m`–`15m` |

**Rule:** never allocate more than roughly half of `MemAvailable` on a production host
with VMs running — avoid OOM-killing guests.

## Test 1 — Guest or bare-metal `stress-ng --verify`

Run on the machine under test (SSH as a user with `sudo` if needed).

```bash
# Example: 2 GiB for 10 minutes (adjust SIZE and timeout)
SIZE=2G
TIMEOUT=10m

stress-ng --vm 1 --vm-bytes "$SIZE" --vm-keep --verify --timeout "$TIMEOUT" --metrics-brief
echo "stress_ng_exit=$?"
```

**PASS:** exit `0`, log shows `passed: 1: vm`, `failed: 0`.

**FAIL:** non-zero exit; log reports bit errors, e.g.:

```text
stress-ng: fail: […] flip: detected N memory errors
stress-ng: fail: […] vm: detected N bit errors while stressing memory
```

On FAIL, note which sub-tests failed (`flip`, `cache-stripe`, `checkerboard`, etc.)
and how long the run lasted before abort.

### Optional heavier guest pass

If the first pass is clean and RAM allows:

```bash
stress-ng --vm 1 --vm-bytes 4G --vm-keep --verify --timeout 15m --metrics-brief
```

## Test 2 — Host `stress-ng --verify` (hypervisor or bare metal)

Same command as Test 1, on the **host** OS. On KVM, guest RAM is host RAM; compare
guest vs host results.

### Mutable host (Fedora, standard RHEL)

```bash
free -h
sudo virsh list --all    # note which VMs are running

stress-ng --vm 1 --vm-bytes 4G --vm-keep --verify --timeout 15m --metrics-brief
echo "stress_ng_4g_exit=$?"

# Optional if first pass clean and MemAvailable > ~12 GiB:
stress-ng --vm 1 --vm-bytes 8G --vm-keep --verify --timeout 15m --metrics-brief
echo "stress_ng_8g_exit=$?"
```

### bootc host via `memtest` toolbox

```bash
free -h
sudo virsh list --all
sudo mkdir -p /run/toolbox

sudo toolbox run -c memtest -- \
  stress-ng --vm 1 --vm-bytes 4G --vm-keep --verify --timeout 15m --metrics-brief
echo "stress_ng_4g_exit=$?"

sudo toolbox run -c memtest -- \
  stress-ng --vm 1 --vm-bytes 8G --vm-keep --verify --timeout 15m --metrics-brief
echo "stress_ng_8g_exit=$?"
```

**VMs do not need to be shut down**, but tests are more thorough with guests off
(more host RAM free for larger `--vm-bytes`).

## Test 3 — tmpfs split (memory vs block storage)

Use when file checksums fail on disk but you need to know if RAM or the storage
path is at fault.

```bash
sudo mkdir -p /mnt/ramtest
sudo mount -t tmpfs -o size=5G tmpfs /mnt/ramtest
sudo chown "$(whoami):$(whoami)" /mnt/ramtest   # if testing as non-root

cd /mnt/ramtest
SIZE_MIB=2048
dd if=/dev/urandom of=pattern.A bs=1M count=$SIZE_MIB status=progress
sync
sha256sum pattern.A | tee pattern.A.sha256

cp -p pattern.A pattern.B
sync
sha256sum pattern.A pattern.B
cmp -s pattern.A pattern.B; echo "create_cmp_exit=$?"

# Overwrite test (repeat 3× if hunting intermittent faults)
cp -p pattern.A pattern.B
sync
sha256sum pattern.A pattern.B
cmp -s pattern.A pattern.B; echo "overwrite_cmp_exit=$?"

sudo umount /mnt/ramtest
```

| tmpfs result | disk result | Points to |
|---|---|---|
| Overwrite FAIL | Overwrite OK | Unlikely pure virtio/disk; check procedure |
| Overwrite OK | Overwrite FAIL | Block device / filesystem / hypervisor storage path |
| Overwrite FAIL | Overwrite FAIL | RAM (or severe kernel bug); run `stress-ng` next |

## Test 4 — Read stability (`drop_caches`)

Confirms whether re-reading a file returns stable hashes (read path vs write path).

```bash
FILE=/path/to/large/file
sudo sh -c 'echo 3 > /proc/sys/vm/drop_caches'
for i in 1 2 3 4 5; do
  echo -n "read#$i "
  sha256sum "$FILE"
done
```

Stable hashes across runs → read path OK at test time. Changing hashes without
writes → intermittent RAM or cache corruption.

## Test 5 — Different-host control

Run Test 1 on a **second** hypervisor (e.g. `hex.lan`, `nuc.lan`) with the same
`SIZE` and `TIMEOUT`. No VM disk images or libvirt config changes required.

```bash
ssh other-host.example 'stress-ng --vm 1 --vm-bytes 2G --vm-keep --verify --timeout 10m --metrics-brief; echo exit=$?'
```

| Host A | Host B | Meaning |
|---|---|---|
| FAIL | PASS | Problem likely specific to host A |
| PASS | PASS | Transient or guest-specific; re-test when symptoms return |
| FAIL | FAIL | Broader issue or methodology; verify before blaming one DIMM |

## Interpretation summary

| Observation | Most likely layer |
|---|---|
| Guest `stress-ng --verify` FAIL | Guest RAM path (on KVM: host RAM backing that guest) |
| Host `stress-ng --verify` FAIL | Host physical RAM |
| Guest FAIL, host PASS | Intermittent fault, different pages, or timing; re-test or cold memtest |
| Guest PASS, host PASS, but file corruption continues | Storage/PCIe path, not steady RAM under `stress-ng` |
| tmpfs overwrite corrupts | RAM (or kernel); not virtio disk alone |
| Kernel MCE/EDAC errors correlate with failures | Host memory hardware |
| Single-bit flips (`cmp -l` XOR is power of two) | Classic soft RAM or transport corruption signature |

### Detecting single-bit flips in files

```bash
cmp -l file.A file.B | while read -r off sa sb; do
  printf 'offset=%s src=0x%02x dst=0x%02x xor=0x%02x\n' \
    "$off" "$((8#$sa))" "$((8#$sb))" "$(( (8#$sa) ^ (8#$sb) ))"
done
```

Single-bit corruption: each line has `xor` equal to `0x01`, `0x02`, `0x04`, … `0x80`.

## Escalation (only if tests fail or corruption returns)

1. Re-hash affected files immediately; capture `cmp -l` XOR output.
2. Re-run guest then host `stress-ng --vm 1 --vm-bytes 2G --verify --timeout 10m`.
3. On hypervisors, note kernel PCIe/NVMe/MCE journal entries near the failure time:

   ```bash
   sudo journalctl -k --since "-24h" --no-pager \
     | grep -iE 'MCE|EDAC|Hardware Error|PCIe Bus Error|I/O error'
   ```

4. Schedule maintenance for **cold `memtest86+`** or physical DIMM slot isolation.
5. Do **not** use `badblocks -w` or disk wipes as a memory diagnostic.

## What not to do

- Do not assume one PASS means RAM is permanently good.
- Do not run destructive memory tests (`memtest` writing to `/dev/mem` beyond
  bounded `stress-ng`) on production without a window.
- Do not conflate clean SMART with healthy PCIe links — check AER separately on NVMe hosts.
- On bootc hosts, do not `dnf install` on the immutable host OS; use the `memtest` toolbox.

## Quick reference — copy/paste

**Guest or bare metal (2G / 10m):**

```bash
sudo dnf install -y stress-ng   # skip on bootc host; use toolbox instead
stress-ng --vm 1 --vm-bytes 2G --vm-keep --verify --timeout 10m --metrics-brief
echo "exit=$?"
```

**bootc host via `memtest` toolbox (4G / 15m):**

```bash
sudo mkdir -p /run/toolbox
sudo toolbox run -c memtest -- \
  stress-ng --vm 1 --vm-bytes 4G --vm-keep --verify --timeout 15m --metrics-brief
echo "exit=$?"
```

**Verification on RHEL (mutable host):**

```bash
rpm -q stress-ng
stress-ng --version
getenforce    # SELinux enforcing is expected; not a test failure
```

**Verification on bootc host (`memtest` toolbox):**

```bash
sudo toolbox run -c memtest -- stress-ng --version
sudo podman ps -a --filter name=memtest --format "{{.Names}} {{.Status}}"
```

## Source

Consolidated from investigation plans:

- `bit-flip_hardware_isolation` — Phase 2 (memory vs storage), Phase 4 (host/guest isolation)
- `opti_stress-ng_rerun` — bootc `memtest` toolbox workflow
- `post-investigation_recommendations` — escalation and operational notes
