# FAQ

## How do I stop DDoS attacks on my Minecraft server?

Use layers, because each one handles a different kind of attack:

1. **Network level.** Traffic floods that fill your server's link can only be stopped before they reach it, by a network with more capacity than the attack. Nothing on the server itself can do this.
2. **Host firewall.** Close every port you do not use, keep backends reachable only from your proxy, and rate limit new connections per IP. See [03-linux-firewall.md](03-linux-firewall.md).
3. **Proxy and server settings.** Online mode, a Velocity proxy with modern forwarding, login rate limits and Paper's packet limiter. See [01-server-properties.md](01-server-properties.md) and [02-proxy-setup.md](02-proxy-setup.md).
4. **Antibot plugins** for join floods. See [05-bot-attacks.md](05-bot-attacks.md).
5. **Do not leak your IP.** Check DNS records, plugins and server list entries.

## What port does Minecraft use?

Minecraft Java Edition uses **TCP port 25565** by default. The query protocol, if enabled, uses UDP on `query.port` (also 25565 by default). RCON, if enabled, uses TCP 25575 by default. Bedrock Edition uses UDP 19132 by default.

You only need TCP 25565 (or your custom port) open for players. Keep query and RCON closed.

## Can a firewall stop a DDoS attack?

Partly. A host firewall stops attacks that are small enough to reach the server without filling its network link: connection floods from a limited number of IPs, scans, attempts on closed ports, and traffic to exposed backends.

It cannot stop a volumetric attack. If the attack sends more traffic than your link can carry, the link is full before your firewall sees a single packet. That has to be filtered upstream.

## Does changing my server port stop DDoS attacks?

No. Attackers usually target your IP address, not one port, and a port scan finds a new port in seconds. A non-default port reduces noise from automated scanners, which is nice, but it is not protection.

## Does an SRV record hide my server IP?

No. An SRV record lets players connect with a domain name while your server runs on a custom port. Anyone can look up the record and the IP it points to.

## How do attackers find my server's IP?

Common ways: DNS lookups of your domain and its other subdomains, old DNS records kept by history sites, server list sites, plugins or messages that show the address, and other services (website, panel, mail) hosted on the same machine. If you use a proxy or protected front, make sure nothing points at the real server address.

## What is the difference between a DDoS attack and a bot attack?

A DDoS attack floods your network or connection handling with traffic; bandwidth spikes and players time out. A bot attack logs in many fake players; bandwidth looks normal, but logins, chat and CPU are overwhelmed. They need different defenses. See [05-bot-attacks.md](05-bot-attacks.md).

## Should I run my server in offline mode?

Not if you can avoid it. Offline-mode servers are the main target of bot tools, because the attacker can join as any name for free. Backends behind a proxy are offline-mode by design, which is fine only when they are firewalled so that only the proxy can reach them.

## Do I need a proxy like Velocity if I only have one server?

You do not need one, but it helps. A proxy gives you a single public entry point for rate limits and antibot plugins, keeps the backend off the internet, and lets you restart or replace backends without changing the address players use.

## Will my host protect me?

Ask before you buy. Many hosts can only null-route your IP during an attack, which takes your server offline until it ends. Ask how attacks against game traffic specifically are handled, and what happens to your server while one is going on.

## Is it illegal to DDoS a Minecraft server?

In most countries, yes. It is usually covered by computer misuse laws. Keep logs and packet captures (see [06-during-an-attack.md](06-during-an-attack.md)) if you want to report it.
