# Bot attacks and join floods

A bot attack is not a network flood. The attacker runs a tool that opens many real Minecraft connections, completes the handshake, and logs in (or tries to) with generated usernames. The traffic is small, so bandwidth graphs look normal, but the server spends CPU on each login, the chat fills with spam, and real players get pushed out or lag.

## How bot attacks usually look

- Dozens to thousands of join attempts per minute, often with random or patterned names (`Player_8231`, `abcdefgh12`).
- Joins coming from many IPs at once: rented proxies, residential proxy networks, or VPN exits.
- Chat or command spam immediately after joining.
- Repeated server list pings or connections that open and close without logging in.
- TPS drops or the main thread freezing during login, while network use stays low.

## Online mode is your first defense

Most botting tools target offline-mode (cracked) servers, because there the attacker can use any username for free. With `online-mode=true` on a single server, or on your proxy, every bot needs a real, paid Minecraft account that authenticates with Mojang. That makes large floods expensive.

If you run an offline-mode server on purpose, you are the main target of these tools and the plugin categories below matter much more.

Remember that backends behind a proxy run offline-mode by design. That is fine only if the backends are firewalled to the proxy (see [02-proxy-setup.md](02-proxy-setup.md)). An exposed offline-mode backend lets bots skip the proxy and all its protection.

## Settings that help

| Setting | Where | Effect |
| --- | --- | --- |
| `login-ratelimit` | Velocity `velocity.toml` | Minimum milliseconds between logins from one IP. |
| `connection_throttle`, `connection_throttle_limit` | BungeeCord `config.yml` | Limits connections per IP per time window. |
| `connection-throttle` | `bukkit.yml` | Same, for a single server without a proxy. Set `-1` on backends behind a proxy. |
| `packet-limiter`, `spam-limiter` | Paper `paper-global.yml` | Kick clients that flood packets, tab completion or recipe requests. |
| `max-joins-per-tick` | Paper `paper-global.yml` | Spreads a burst of joins over several ticks. |
| `white-list`, `enforce-whitelist` | `server.properties` | Lock the server to known players during an attack. |

Details for each are in [01-server-properties.md](01-server-properties.md) and [02-proxy-setup.md](02-proxy-setup.md).

## Plugin categories that help

These are kinds of plugins, not specific products. You can find maintained options for each on Hangar (PaperMC's plugin repository) and Modrinth. Prefer open source projects with recent releases and an active issue tracker, and test on a staging server first. Install proxy-side protection on the proxy, not on every backend.

**Proxy-level antibot.** Runs on Velocity or BungeeCord and inspects connections before they reach a backend. Typical checks: join rate across the whole server (not just per IP), whether the client behaves like a real game client (gravity and movement checks, correct packet order, keepalive replies), username patterns, and how many accounts share one IP. When a flood is detected, many switch to a stricter mode automatically and let known players through while new ones are verified.

**Limbo or verification servers.** New or unverified players are first sent to a lightweight virtual world on the proxy, which does not load a real backend. They must pass a check (fall naturally, solve a map captcha, wait out a timer) before being forwarded. Bots that cannot pass never touch your real servers.

**VPN and proxy detection.** Looks up each joining IP against a list or an external service and blocks known VPN, hosting and proxy ranges. Useful against cheap bot traffic from rented servers. Drawbacks: some lookups need an API key with rate limits, and you will block some real players who use a VPN. Many servers enable this only during an attack.

**Name and chat filters.** Block usernames matching patterns used by a running attack, and limit how fast new accounts can chat or run commands. Cheap and easy to adjust during an attack.

**Authentication plugins for offline-mode servers.** If you run offline-mode on purpose, an auth plugin requiring a password or registration stops impersonation of existing players. It does not stop a flood of new accounts by itself; combine it with the categories above.

## What a firewall can and cannot do against bots

A firewall (see [03-linux-firewall.md](03-linux-firewall.md)) can:

- Limit how fast one IP opens connections. This stops naive tools that use a single IP or a few.
- Block an IP or range you have identified, quickly and cheaply.
- Keep bots off exposed backends and closed ports.

A firewall cannot:

- Read usernames, chat or game behavior. It only sees addresses, ports and packet rates.
- Tell a bot from a player when each bot uses a different residential IP and connects at a normal pace. Per-IP limits do nothing against one connection per IP from ten thousand IPs.
- Stop bots that already passed the handshake from spamming inside the game.

Bot defense is mostly a game-layer problem, solved on the proxy and server. The firewall handles the crude cases.

## A practical baseline

1. Run `online-mode=true` on the server or proxy.
2. Put a Velocity proxy in front, with modern forwarding and firewalled backends.
3. Keep `login-ratelimit` on and Paper's packet limiter at its defaults.
4. Install one proxy-level antibot or limbo verification plugin.
5. Know the commands to turn on the whitelist and to block an IP, before you need them.
