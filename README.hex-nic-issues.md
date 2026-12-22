# `hex.lan` NIC link and transmit hangs

## Findings

On 2026-12-22, `hex.lan` logged repeated `e1000e ... eno2: Detected Hardware Unit Hang` messages, followed by `NIC Link is Down` and then `NIC Link is Up 1000 Mbps Full Duplex`. NetworkManager recorded a carrier change and reacquired the `192.168.1.5` DHCP lease. Reseating the cable restored connectivity by forcing the link to renegotiate.

The NIC is an Intel Ethernet Connection (11) I219-LM (`8086:0d4c`, PCI `0000:00:1f.6`) using `e1000e`, on Fedora 44 kernel `7.3.6-200.fc44.x86_64`. Before mitigation, TSO and both TCP segmentation features were enabled.

This is a transmit-side NIC/driver hang, rather than evidence of DHCP failure. A close public report describes the same PCI ID with `e1000e` transmit hangs during bridged VM traffic with TSO enabled. An upstream investigation describes TSO-triggered I219 transmit hangs. These reports make TSO a plausible trigger, but do not independently prove it caused this incident.

References:

- [Debian report for I219-LM `8086:0d4c` transmit hang with bridged VM traffic and TSO](https://lists.debian.org/debian-kernel/2026/11/msg00570.html)
- [Upstream e1000e TSO erratum investigation](https://lists.openwall.net/netdev/2026/10/20/730)
- [Upstream I219 reset and transmit-hang discussion](https://lore-kernel.gnuweeb.org/stable/d2a044bd9f47e503ff3073c40af9338931171c75.camel%40dirkwinkel.cc/T/)

## Mitigation applied

Disabled TCP segmentation offload on `eno2` in the active NetworkManager profile and immediately at runtime, without restarting the interface:

```bash
sudo nmcli connection modify eno2 ethtool.feature-tso off
sudo ethtool -K eno2 tso off
```

Verified on `hex.lan`: the profile value is `off`; live `tcp-segmentation-offload`, `tx-tcp-segmentation`, and `tx-tcp6-segmentation` are all `off`. NetworkManager retains the setting across reactivation and reboot. Expect a possible reduction in transmit throughput.

To verify later:

```bash
nmcli -g ethtool.feature-tso connection show eno2
ethtool -k eno2 | grep -E 'tcp-segmentation-offload|tx-tcp-segmentation|tx-tcp6-segmentation'
journalctl -k -g 'Detected Hardware Unit Hang|eno2: NIC Link is'
```

If hangs recur with TSO disabled, check the Ethernet cable and switch port and capture the new kernel log. Keep Fedora kernel updates current for upstream e1000e fixes.

## Throughput check

`iperf3` was not installed on either `hex.lan` or `micro.lan`, so no packages were installed. A quick 1 GiB TCP stream test was run over the existing SSH connection to `micro.lan` (`192.168.1.6`) in each direction:

```bash
# hex.lan -> micro.lan
dd if=/dev/zero bs=1M count=1024 status=none | ssh -F /dev/null -o BatchMode=yes -o ConnectTimeout=8 micro.lan 'cat >/dev/null'

# micro.lan -> hex.lan
ssh -F /dev/null -o BatchMode=yes -o ConnectTimeout=8 micro.lan 'dd if=/dev/zero bs=1M count=1024 status=none' >/dev/null
```

Results (including SSH setup and encryption overhead):

| Direction | Payload | Elapsed | Approx. throughput |
| --- | ---: | ---: | ---: |
| `hex.lan` to `micro.lan` | 1 GiB | 17.26 s | 498 Mbit/s |
| `micro.lan` to `hex.lan` | 1 GiB | 36.27 s | 237 Mbit/s |

This is a rough end-to-end result, not a pure NIC line-rate measurement; SSH encryption and CPU limits can reduce it. The interface remained up after the test, and no new kernel entries were found in the following 15-minute journal check.

For a more accurate comparison, install `iperf3` on both wired hosts, run `iperf3 -s` on `micro.lan`, then run these from `hex.lan`:

```bash
iperf3 -c 192.168.1.6 -P 4 -t 30
iperf3 -c 192.168.1.6 -P 4 -t 30 -R
```

On Fedora/RHEL, verify the package with `dnf list installed iperf3` and verify TSO remains disabled with `ethtool -k eno2 | grep -E 'tcp-segmentation-offload|tx-tcp-segmentation|tx-tcp6-segmentation'`.
