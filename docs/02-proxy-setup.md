# Proxy setup and backend firewalling

A proxy (Velocity or BungeeCord) sits between players and your backend servers. Players connect to the proxy; the proxy authenticates them with Mojang and forwards them to a backend. This gives you one public entry point to rate limit and filter, and lets you keep backends off the internet entirely.

Velocity is the actively developed option from the PaperMC team. Use it for new networks unless a plugin you depend on only supports BungeeCord.

## The backend bypass exploit

Backends behind a proxy run with `online-mode=false`, because the proxy already did the authentication. The proxy then tells the backend who the player is.

With BungeeCord legacy forwarding (`ip_forward: true` plus `bungeecord: true` in `spigot.yml`), that information is sent as plain text in the handshake. Nothing proves it came from your proxy. If an attacker can reach a backend port directly, they can connect with a modified client, claim to be any player (including an operator), and skip the proxy and every plugin on it.

This is not theoretical. Scanners look for exposed offline-mode backends all the time.

The fix has two parts, and you want both:

1. Use forwarding the backend can verify (Velocity modern forwarding, or a token plugin for BungeeCord).
2. Firewall the backends so only the proxy can reach them.

## Velocity with modern forwarding

Modern forwarding signs the player data with a shared secret. The backend rejects connections that are not signed with it. It requires Minecraft 1.13 or newer on the backend.

### velocity.toml (proxy)

Relevant keys only. Edit your generated file.

```toml
# CHANGE_ME: the address and port players connect to.
bind = "0.0.0.0:25565"

# Authenticate players with Mojang. Keep true.
online-mode = true

# Require 1.19+ clients to present a valid signed profile key.
force-key-authentication = true

# Same ISP/AS check as prevent-proxy-connections in server.properties. Blocks
# some VPN joins, can kick players on mobile or dual-stack networks. Not DDoS protection.
prevent-client-proxy-connections = false

# Use signed forwarding.
player-info-forwarding-mode = "modern"

# File containing the shared secret. Velocity creates it with a random value
# on first start. Keep it private.
forwarding-secret-file = "forwarding.secret"

[servers]
# CHANGE_ME: backend addresses. Use 127.0.0.1 if backends are on this host,
# or a private network address if you have one.
lobby = "127.0.0.1:25566"
survival = "127.0.0.1:25567"
try = ["lobby"]

[advanced]
# Milliseconds a single IP must wait between logins. 0 disables. The default
# is 3000. This is your main per-IP join limit.
login-ratelimit = 3000

# Milliseconds to wait when connecting to a backend.
connection-timeout = 5000

# Milliseconds of silence before a connection is dropped.
read-timeout = 30000

# Compression for proxy-to-player traffic, in bytes. 256 is the default.
# Backends may set network-compression-threshold=-1 so compression only
# happens here (see docs/01-server-properties.md).
compression-threshold = 256

# Only enable if a trusted front sends the PROXY protocol header. If enabled
# on a port that clients reach directly, any client can claim any IP.
haproxy-protocol = false

[query]
enabled = false
```

### Backend (Paper)

`server.properties`:

```properties
online-mode=false
server-ip=127.0.0.1
server-port=25566
```

`config/paper-global.yml`:

```yaml
proxies:
  velocity:
    enabled: true
    online-mode: true
    secret: 'CHANGE_ME_CONTENTS_OF_forwarding.secret'
```

`spigot.yml`:

```yaml
settings:
  bungeecord: false
```

`bukkit.yml`:

```yaml
settings:
  connection-throttle: -1
```

Restart the backend. Then try to connect straight to the backend address from your own client. A correctly configured backend refuses you with a message that you must connect through the proxy. If it lets you in, forwarding is not set up and the backend is exposed.

## BungeeCord

### config.yml (proxy)

```yaml
online_mode: true
ip_forward: true

# Milliseconds an IP must wait between connections, and how many it may make
# in that window before being throttled.
connection_throttle: 4000
connection_throttle_limit: 3

prevent_proxy_connections: false

listeners:
- host: 0.0.0.0:25565   # CHANGE_ME
  query_enabled: false
  proxy_protocol: false

servers:
  lobby:
    address: 127.0.0.1:25566   # CHANGE_ME
    restricted: false
```

### Backend

`spigot.yml`:

```yaml
settings:
  bungeecord: true
```

`server.properties`: `online-mode=false`, `server-ip=127.0.0.1` (or private IP), `server-port=25566`.

`bukkit.yml`: `connection-throttle: -1`.

Legacy forwarding has no built-in verification. A token plugin (installed on both the proxy and each backend) adds a secret to the handshake that the backend checks. BungeeGuard is the long-standing open source option for this. Even with a token plugin, firewall the backends.

## Firewalling the backends

Everything above assumes nobody but the proxy can open a TCP connection to a backend port. Make that true at the network level.

### Proxy and backends on the same host

Bind every backend to `127.0.0.1` (`server-ip=127.0.0.1`). The backend then does not listen on any public interface. Confirm it:

```sh
ss -tlnp | grep java
```

You want to see `127.0.0.1:25566`, not `0.0.0.0:25566` or `*:25566`. Only the proxy port should be on `0.0.0.0` or `*`.

Keep a host firewall anyway (see [03-linux-firewall.md](03-linux-firewall.md)); a single mistyped `server-ip` should not expose a backend.

### Proxy and backends on different hosts

On each backend host, allow the backend ports only from the proxy's IP. In [configs/nftables/minecraft.nft](../configs/nftables/minecraft.nft), this is Section B:

```nft
ip saddr $PROXY_IPV4 tcp dport $BACKEND_PORTS ct state new accept
ip6 saddr $PROXY_IPV6 tcp dport $BACKEND_PORTS ct state new accept
```

With the `policy drop` on the input chain, every other source is refused. Remove Section A (the public game port) from backend-only hosts.

If your provider offers a private network between your machines, bind the backends to the private address and allow only the proxy's private address.

Test from a machine that is not the proxy:

```sh
nc -vz -w 3 BACKEND_PUBLIC_IP 25566
```

It should time out. Then test from the proxy; it should connect.

### Docker and panel hosts

If backends run inside Docker (for example under a game panel), published container ports are forwarded by Docker's own rules and do not pass through the host's `input` chain. A host firewall like the one in this repo does not filter them. Either do not publish backend ports at all (put the proxy and backends on the same Docker network), or add your restrictions where Docker documents them (the `DOCKER-USER` chain).

## Hiding the real address

A proxy only helps if attackers cannot find and hit the backends or the host behind it. Common leaks:

- DNS records for other subdomains (panel, website, mail) pointing at the same IP.
- Old DNS records from before you moved; DNS history sites keep them.
- Plugins or server list sites that display the backend address.
- Connecting players to a backend by IP in a plugin message or transfer.

If the address has already leaked and attacks keep landing on it, changing to a new IP is often the only real fix.
