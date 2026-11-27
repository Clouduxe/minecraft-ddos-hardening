# Kernel network tuning

[configs/sysctl/99-minecraft-hardening.conf](../configs/sysctl/99-minecraft-hardening.conf) sets Linux kernel network options that help a server survive SYN floods and spoofed traffic, and that close a few old attack paths. Every line in the file has a one-line reason.

These settings help the server handle what reaches it. Like the firewall, they cannot help when the network link itself is full.

## Test first

Changing kernel network settings on a live server can break things in ways that are hard to see from inside an SSH session. Before you rely on this file:

- Apply it on a staging server or during a quiet hour.
- Keep a second SSH session open while you apply it.
- Check that players can join and that the proxy can still reach backends.
- Know how to undo it: delete the file from `/etc/sysctl.d/` and reboot.

## Install

```sh
sudo cp configs/sysctl/99-minecraft-hardening.conf /etc/sysctl.d/
sudo sysctl --system
```

`sysctl --system` prints each value as it is applied. Any line that fails shows an error; the rest still apply.

## The values and why

| Setting | Value | Why |
| --- | --- | --- |
| `net.ipv4.tcp_syncookies` | `1` | When the SYN queue is full, the kernel answers with SYN cookies instead of dropping new connections. The main defense against SYN floods that reach the server. Already `1` on most distributions. |
| `net.ipv4.tcp_max_syn_backlog` | `8192` | More room for half-open connections before cookies kick in. |
| `net.core.somaxconn` | `4096` | Cap for the queue of accepted connections waiting for the application. Default on kernels 5.4 and newer. |
| `net.ipv4.tcp_synack_retries` | `2` | Half-open connections from spoofed sources are given up after about 7 seconds instead of about a minute. |
| `net.ipv4.conf.*.rp_filter` | `1` | Drops packets with a source address that would not route back out the interface they came in on. Strict mode. |
| `*.accept_redirects` | `0` | Ignore ICMP redirects that could alter routes. |
| `*.send_redirects` | `0` | A game server is not a router. |
| `*.accept_source_route` | `0` | Refuse packets that dictate their own route. |
| `net.ipv4.icmp_echo_ignore_broadcasts` | `1` | Do not answer broadcast pings. |
| `net.ipv4.icmp_ignore_bogus_error_responses` | `1` | Do not fill logs with malformed ICMP errors. |
| `net.ipv4.tcp_rfc1337` | `1` | Stray RST packets cannot kill sockets in TIME-WAIT early. |
| `net.core.netdev_max_backlog` | `16384` | More packets can queue for processing during short bursts. |
| `net.ipv4.tcp_fin_timeout` | `15` | Orphaned connections in FIN-WAIT-2 are cleaned up after 15 seconds instead of 60. |
| `net.netfilter.nf_conntrack_max` | `262144` | Bigger connection tracking table. When it fills, the kernel drops new connections and logs `nf_conntrack: table full, dropping packet`. |

## Things to watch for

**Multi-homed hosts and `rp_filter`.** If your server has more than one network interface or uses asymmetric routing (traffic comes in on one interface and leaves on another), strict mode (`1`) drops legitimate traffic. Use `2` (loose mode) instead.

**Per-interface `rp_filter`.** The kernel uses the higher of the `all` value and the interface's own value. Some distributions set interfaces to `2`, which keeps loose mode even with `all` set to `1`. Check with `sysctl net.ipv4.conf.eth0.rp_filter` (replace `eth0` with your interface).

**Connection tracking module.** The `net.netfilter.nf_conntrack_max` key only exists once the `nf_conntrack` kernel module is loaded. If sysctl runs at boot before the firewall loads the module, that line fails. Load the module at boot:

```sh
echo nf_conntrack | sudo tee /etc/modules-load.d/nf_conntrack.conf
```

Each tracked connection uses roughly 300 bytes of kernel memory, so 262144 entries is around 80 MB at most. On a very small VPS, use a lower value. Check current use with:

```sh
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max
```

**Container VPS.** On container-based virtual servers (OpenVZ, LXC), the host controls the kernel and most of these keys cannot be changed from inside. `sysctl --system` reports permission errors. That is expected; ask your provider or skip this step.

**Distribution defaults.** Several of these values are already the default on current distributions. Setting them explicitly does no harm and protects you if a package or image changes them.

## Left out on purpose

- `net.ipv4.tcp_tw_recycle`: removed from Linux in kernel 4.12. It broke clients behind NAT.
- `net.ipv4.tcp_timestamps = 0`: often suggested in old guides. Timestamps are needed for SYN cookies to carry TCP options and for protection against wrapped sequence numbers.
- Large buffer size changes (`rmem`, `wmem`): Minecraft traffic per player is small. Raising these does not help against attacks and wastes memory.
