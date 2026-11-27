# During an attack

Work through this in order. Most of it takes a few minutes. Write down times as you go; you will want them later.

## 1. Figure out what kind of problem it is

Symptoms overlap, so check before you change anything.

**Is the network saturated?** Watch traffic on the main interface (replace `eth0` with yours, from `ip -br link`):

```sh
# Live traffic per interface. Install with: sudo apt install nload
nload eth0

# Or without extra tools: bytes received, sampled twice, 1 second apart.
cat /sys/class/net/eth0/statistics/rx_bytes; sleep 1; cat /sys/class/net/eth0/statistics/rx_bytes
```

If incoming traffic sits at or near your port speed, or SSH itself is slow and dropping, it is a volumetric attack. Skip to step 2.

**Is it a connection or SYN flood?**

```sh
ss -s                                          # totals per socket state
ss -tn state syn-recv | wc -l                  # half-open connections
cat /proc/sys/net/netfilter/nf_conntrack_count # tracked connections
cat /proc/sys/net/netfilter/nf_conntrack_max
sudo dmesg | grep -i 'table full'              # conntrack table overflow
```

Thousands of `syn-recv` sockets, or a conntrack count near the max, point to a connection flood that reaches the server.

**Is it bots?** Check the server or proxy console and logs for a stream of joins with strange names, many joins per second, or chat spam. Bandwidth will usually look normal.

**Is it the server itself?** A plugin bug, a lag machine or a full disk can look like an attack. Check TPS (`/tps` on Paper), CPU (`top`), and disk (`df -h`).

## 2. Volumetric attack: contact your host

If the link is full, nothing you run on the server will fix it. Your firewall, kernel settings and plugins are behind the bottleneck.

- Open a ticket with your hosting provider. Give them the server IP, when it started, and what you see (incoming traffic rate, ports affected if you know).
- Ask whether they can filter it, or whether they have null-routed your IP. A null route blocks all traffic to the IP, including the attack, until it is lifted.
- Do not keep restarting the server. It does not help and can corrupt worlds if a restart is cut off.

If this keeps happening, you need protection upstream of your server that can absorb more traffic than the attacks send.

## 3. Connection flood or bots: tighten what you control

Work from least to most disruptive to players.

```sh
# How many attempts the per-IP limit dropped (counter on the rate-limit rules).
sudo nft list chain inet filter input

# Sources that opened new connections in the last minute.
sudo nft list set inet filter mc_rate_v4

# Top source IPs by current connection count on the game port.
ss -tn state established '( sport = :25565 )' | awk 'NR>1 {sub(/:[0-9]+$/, "", $4); print $4}' | sort | uniq -c | sort -rn | head -20
```

The `awk` part strips the port from each peer address. IPv4 players on a dual-stack listener show as `[::ffff:a.b.c.d]`. Change `25565` if your port differs.

Block a specific IP or range for the rest of the session (it is lost on reload or reboot):

```sh
sudo nft insert rule inet filter input ip saddr 192.0.2.0/24 drop   # CHANGE_ME
```

`192.0.2.0/24` is a placeholder. Use the range you saw in the output.

In game or on the proxy:

1. Turn on the whitelist: `whitelist on` in the console (`enforce-whitelist=true` also kicks online players who are not on it). The whitelist is per server. On a proxy network, turn it on for each backend, or use a proxy-side whitelist plugin, since Velocity has no built-in whitelist and bots still reach the proxy.
2. Switch your antibot or limbo plugin to its strict mode, if it has one.
3. Turn on VPN or proxy detection if you keep it disabled normally.
4. Raise `login-ratelimit` on Velocity (for example to 5000) so each IP waits longer between logins. Restart the proxy to apply it.

## 4. Check whether your real address leaked

If you use a proxy or protected front and attacks still land on the server directly, the address is known.

- List every DNS record for your domains. Any record (panel, website, mail, old subdomains) pointing at the server IP leaks it.
- Search your plugins and server list entries for the raw IP.
- Check whether backends listen on public interfaces: `ss -tlnp | grep java`.

A leaked IP that keeps getting hit usually needs to be replaced with a new one, after the leaks are closed.

## 5. Keep evidence

Useful for your host, and for reporting abuse:

```sh
# Capture 5000 packets on the game port to a file. CHANGE_ME: interface and port.
sudo tcpdump -ni eth0 -c 5000 -w attack-$(date +%Y%m%d-%H%M).pcap port 25565
```

Also keep server and proxy logs from the time window, and any messages from the attacker (screenshots, Discord messages). Do not engage with the attacker; replies tend to prolong attacks.

## 6. Afterward

- Remove temporary blocks and whitelist mode once traffic is normal.
- Write down what you saw, what worked and what did not.
- Close the gaps: firewall the backends, remove leaked DNS records, rotate the IP if needed.
- Review the rest of this guide with the attack fresh in mind.
