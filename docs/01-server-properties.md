# Server settings that reduce exposure

These are settings that exist in vanilla `server.properties`, Bukkit/Spigot config files, and Paper's global config. None of them stop a network flood. They reduce what an attacker can reach, how cheaply a single client can hurt the server, and how much a bot flood costs you in CPU.

Paper snippets below reflect the `config/paper-global.yml` layout used since Paper 1.19. Do not paste them over your file. Open the file your server generated, find each key, and change the value. Key names and defaults can shift between versions, so trust your generated file over this page.

Purpur is a fork of Paper and reads the same files, plus its own `purpur.yml`. Everything on this page applies to it.

Restart the server after changing these files. A reload is not enough for most of them.

## server.properties

### Single server (no proxy)

```properties
# Players must log in with a real Microsoft account. Keep this true unless
# you are behind a proxy that does the authentication (see below).
online-mode=true

# Turn off the UDP query protocol. It exposes player names, plugins and
# version to anyone who asks, and nothing a normal player uses needs it.
enable-query=false

# Turn off RCON unless you actively use it. If you do use it, set a long
# random password and block the port in your firewall so only you can reach it.
enable-rcon=false

# Maximum packets a client may send before being kicked. 0 (the default) disables it.
# Paper's packet limiter (below) is more flexible; if you use Paper, you can
# leave this at 0 and rely on that instead.
rate-limit=0

# Packets larger than this many bytes get compressed. 256 is the default.
# Lower values cost more CPU per player. Do not set it very low to "save
# bandwidth"; under a join flood, compression CPU adds up.
network-compression-threshold=256

# Optional: hide the player list from the server list ping.
hide-online-players=false

# Optional: during a bot attack, turning on the whitelist is the fastest way
# to keep unknown accounts out. enforce-whitelist kicks online players who
# are not on the list when the whitelist is reloaded.
white-list=false
enforce-whitelist=false
```

About `prevent-proxy-connections`: when `true` and `online-mode=true`, the server kicks players if the ISP/AS it sees differs from the one Mojang's authentication server saw. This blocks some VPN and relay joins. It is not DDoS protection, and it can kick legitimate players on mobile or dual-stack networks where the two connections come from different networks. It does nothing on an offline-mode backend behind a proxy. Leave it `false` unless you have a specific reason.

### Backend behind a proxy

```properties
# The proxy authenticates players, so the backend runs in offline mode.
# This is only safe when the backend is firewalled so ONLY the proxy can
# reach it. See docs/02-proxy-setup.md.
online-mode=false

# If the proxy runs on the same machine, bind the backend to loopback so it
# is not reachable from the internet at all.
server-ip=127.0.0.1

# Pick a port that is not the public one, for example 25566.
server-port=25566

# -1 turns compression off. The proxy compresses traffic to players with
# its own compression-threshold. When the proxy is on the same host or a
# fast private link, many networks turn backend compression off to save
# CPU. This is a common choice, not an official requirement; test it.
network-compression-threshold=-1

enable-query=false
enable-rcon=false
```

If the proxy and backend are on different machines, use a private network address for `server-ip` if you have one, and firewall the port anyway.

## bukkit.yml

```yaml
settings:
  # Milliseconds a single IP must wait between connection attempts.
  # Default 4000. Keep it on a single server with no proxy.
  connection-throttle: 4000
```

Behind a proxy, every player connects to the backend from the proxy's IP. The throttle would then block real players who join close together. Set it to `-1` on backends behind a proxy:

```yaml
settings:
  connection-throttle: -1
```

Put connection rate limits on the proxy instead (see `login-ratelimit` in Velocity and `connection_throttle` in BungeeCord in [02-proxy-setup.md](02-proxy-setup.md)).

## spigot.yml

```yaml
settings:
  # true only for BungeeCord legacy forwarding. Keep false for Velocity
  # modern forwarding, which is configured in paper-global.yml instead.
  bungeecord: false

  # Seconds without a keepalive response before a player is dropped.
  timeout-time: 60
```

If you run BungeeCord with `ip_forward: true`, set `bungeecord: true` here. Read the backend bypass section in [02-proxy-setup.md](02-proxy-setup.md) first; this setting makes an unfirewalled backend trivially exploitable.

## Paper: config/paper-global.yml

### Packet limiter

Paper kicks or drops clients that send packets faster than a set rate. This limits what a single malicious client (crash clients, packet spam) can do to the main thread. The defaults in current Paper source look like this; the key format for packet names in `overrides` has changed between versions, so keep whatever your generated file uses:

```yaml
packet-limiter:
  all-packets:
    action: KICK
    interval: 7.0
    max-packet-rate: 500.0
  kick-message: '<red><lang:disconnect.exceeded_packet_rate>'
  overrides:
    ServerboundPlaceRecipePacket:
      action: DROP
      interval: 4.0
      max-packet-rate: 5.0
```

- `interval` is the window in seconds over which Paper measures each client's packet rate; `max-packet-rate` is the limit that rate is compared with.
- `action` is `KICK` or `DROP`.
- `overrides` sets limits for one packet type by class name. Add overrides only for a packet you have seen abused; a wrong class name or a too tight limit kicks normal players.

The defaults are sensible. Lowering `max-packet-rate` much below 500 risks kicking players with high ping who send packets in bursts.

### Spam limiter

```yaml
spam-limiter:
  incoming-packet-threshold: 300
  recipe-spam-increment: 1
  recipe-spam-limit: 20
  tab-spam-increment: 1
  tab-spam-limit: 500
```

Tab completion and recipe book packets can be spammed to load the server. These limits kick clients that do it. The defaults are fine for most servers.

### Book size limits

Oversized written books have been used to bloat chunks and crash servers. Paper caps them:

```yaml
item-validation:
  book-size:
    page-max: 2560
    total-multiplier: 0.98
```

Keep the defaults unless players report legitimate books being cut off.

### Joins per tick

Paper has a `max-joins-per-tick` setting that limits how many players may join in a single tick. During a join flood this spreads the work over several ticks instead of freezing one. In current versions it lives under `misc` in `paper-global.yml` (`misc.max-joins-per-tick`, default `5`); older versions kept it elsewhere, so search your generated file if you do not find it there. The default is fine for most servers. Lowering it slows real joins during busy times.

### Proxy forwarding

On a backend behind Velocity with modern forwarding:

```yaml
proxies:
  velocity:
    enabled: true
    online-mode: true
    secret: 'CHANGE_ME_SAME_SECRET_AS_PROXY_forwarding.secret'
  proxy-protocol: false
```

- `secret` must match the contents of Velocity's `forwarding.secret` file exactly.
- `online-mode: true` here means "the proxy is in online mode". The backend's own `server.properties` still has `online-mode=false`.
- Keep `proxy-protocol: false` unless something in front of this server sends the PROXY protocol header. If you enable it on a port that clients can reach directly, any client can send a fake header and claim any IP.

On a backend behind BungeeCord, Paper reads `proxies.bungee-cord.online-mode`, and forwarding itself is switched on with `settings.bungeecord: true` in `spigot.yml`.

## Quick checklist

| Setting | File | Single server | Backend behind proxy |
| --- | --- | --- | --- |
| `online-mode` | server.properties | `true` | `false` (firewalled) |
| `enable-query` | server.properties | `false` | `false` |
| `enable-rcon` | server.properties | `false` or firewalled | `false` or firewalled |
| `server-ip` | server.properties | empty | `127.0.0.1` or private IP |
| `network-compression-threshold` | server.properties | `256` | `-1` (optional, see above) |
| `connection-throttle` | bukkit.yml | `4000` | `-1` |
| `proxies.velocity.enabled` | paper-global.yml | `false` | `true` (Velocity) |
| `settings.bungeecord` | spigot.yml | `false` | `true` only for BungeeCord |
