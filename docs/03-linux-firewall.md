# Linux firewall with nftables

The ruleset in [configs/nftables/minecraft.nft](../configs/nftables/minecraft.nft) gives a Minecraft host a sane default: drop everything inbound except what you list.

## What a host firewall can and cannot do

It can:

- Close every port you did not mean to open (query, RCON, databases, panels).
- Make backends reachable only from your proxy.
- Drop invalid packets and connection attempts that do not start with a SYN.
- Limit how fast a single IP can open new connections to the game port.

It cannot stop a volumetric DDoS. If an attack sends more traffic than your server's network link can carry, the link is full before a single packet reaches your firewall. Dropping packets on the server does not make the pipe wider. Players time out no matter how good your rules are. Stopping that kind of attack has to happen upstream, on a network with more capacity than the attack, before the traffic reaches your server.

It also cannot tell a bot from a player when each bot uses a different IP and connects at a normal pace. See [05-bot-attacks.md](05-bot-attacks.md).

## What the ruleset does

| Rule | Purpose |
| --- | --- |
| `policy drop` on input | Anything not explicitly allowed is dropped. |
| `ct state invalid drop` | Drops packets conntrack cannot match to a valid connection. |
| `ct state established,related accept` | Lets replies and ongoing connections through. |
| `iif "lo" accept` | Allows loopback, needed when a proxy and backends share a host. |
| `tcp flags ... != syn ct state new drop` | A new connection must start with a bare SYN. |
| ICMP and ICMPv6 rules | Rate limited ping, plus the IPv6 neighbor discovery that IPv6 needs to work. |
| SSH rule | Keeps you able to log in. |
| Section A | Public game port, with a per-source new-connection limit. |
| Section B | Backend ports, open only to the proxy's IP. |
| No rule for query or RCON | Closed by the drop policy. |

### The per-source rate limit

```nft
meta nfproto ipv4 tcp dport $MC_PORT ct state new update @mc_rate_v4 { ip saddr limit rate over 10/second burst 30 packets } counter drop
```

Each source address gets its own entry in a dynamic set, with its own rate counter. A source that opens new connections faster than 10 per second (after a burst of 30) has the extra attempts dropped. Entries expire one minute after the source's last new connection. Existing connections are not affected; this only counts new ones.

Each set holds up to 65535 addresses. If a flood comes from more sources than that within a minute, the set fills, new sources are not added, and their connections are no longer limited per source. Per-source limits work best against floods from a modest number of addresses.

The defaults are deliberately loose. Many players can share one IP (carrier-grade NAT on mobile networks, schools, dorms, households), and every refresh of the server list opens a new connection. Tighten them only after watching real traffic.

IPv6 sources are counted per full address. An attacker with an IPv6 prefix can rotate addresses inside it. If that becomes a problem, consider whether you need IPv6 on the game port at all.

The `counter` on each rule records how many connection attempts it dropped. To see it, and the sources seen in the last minute:

```sh
sudo nft list chain inet filter input     # counter values on the rate-limit rules
sudo nft list set inet filter mc_rate_v4  # sources that opened new connections in the last minute
```

## Before you load it

1. **This replaces your entire firewall.** The file starts with `flush ruleset`, which removes every existing nftables rule on the host, including rules created by Docker, ufw, firewalld and fail2ban. If you use any of those, merge the parts you need into your existing setup instead of loading this file.
2. **Docker and panel hosts.** Ports published by Docker containers are forwarded by Docker's own rules and do not pass through the `input` chain, so this ruleset does not filter them. The `forward` chain with `policy drop` in this file would also break container networking. On a Docker host, put restrictions in the `DOCKER-USER` chain as Docker documents, and do not load this file as-is.
3. **Edit every `CHANGE_ME`.** SSH port, game port, backend ports, proxy IPs. The placeholder addresses (`203.0.113.10`, `2001:db8::10`) are reserved for documentation and will never match a real proxy.
4. **Remove the section you do not need.** Single server or proxy host: keep Section A, delete Section B. Backend host with the proxy on another machine: keep Section B, delete Section A. Proxy and backends on one host: keep Section A only; backends bound to `127.0.0.1` are reached over loopback.
5. **RCON and query stay closed.** If you really need RCON from outside, allow it only from your own IP, never from everywhere.

## Loading it without locking yourself out

A typo in the SSH rule can cut off your only way in. Use a timed rollback.

```sh
# Install nftables if needed (Debian/Ubuntu).
sudo apt install nftables

# Check the syntax without applying anything.
sudo nft -c -f configs/nftables/minecraft.nft

# Start a rollback timer: in 2 minutes, remove all rules (which leaves the
# host fully open, not locked). systemd runs it, so it still fires even if
# your current SSH session drops.
sudo systemd-run --unit=mc-rollback --on-active=120 /usr/sbin/nft flush ruleset

# Apply the ruleset.
sudo nft -f configs/nftables/minecraft.nft
```

Your current SSH session may freeze after loading: connections that were open before the firewall started are not known to connection tracking and can be dropped by the "must start with a SYN" rule. That is why the rollback runs from systemd and not from your shell.

Now open a **new** SSH session. If it connects, cancel the rollback:

```sh
sudo systemctl stop mc-rollback.timer

# Confirm it is gone. This should print nothing.
systemctl list-timers --all | grep mc-rollback
```

After two minutes, run `sudo nft list ruleset` and check that `table inet filter` is still there. If it is gone, the rollback was not cancelled; load the file again.

If the new session does not connect, wait two minutes; the rules are removed and you can fix the file.

Also check that players can join and that the proxy can reach the backends before you make it permanent.

## Making it permanent

On Debian and Ubuntu, the `nftables` service loads `/etc/nftables.conf` at boot.

```sh
sudo cp configs/nftables/minecraft.nft /etc/nftables.conf
sudo systemctl enable --now nftables
```

On other distributions, check where your nftables service reads its config from.

If `iptables` rules are also loaded on the host (for example by another tool), both sets of rules apply and a packet must pass both. Pick one tool.

## Useful commands

```sh
sudo nft list ruleset                  # show everything that is loaded
sudo nft list chain inet filter input   # rules with counter values
sudo nft list set inet filter mc_rate_v4
sudo nft list set inet filter mc_rate_v6
ss -tlnp                               # which ports are listening, and on which address
```

## Optional: restrict SSH

If you always connect from known addresses, replace the SSH rule:

```nft
ip saddr { 198.51.100.0/24 } tcp dport $SSH_PORT ct state new accept
```

`198.51.100.0/24` is a placeholder. Only do this if you have another way in (a provider console) when your home IP changes. Using SSH keys and disabling password login protects you more than changing the port does.
