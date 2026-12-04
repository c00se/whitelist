# whitelist

Hostnames the UniFi gateway always allows, even if [c00se/blocklist](https://github.com/c00se/blocklist) blocks them.

| Item | Value |
|---|---|
| UniFi list | `DOM-WHITELIST` (Domain, Dynamic, synced every 24 h) |
| URL UniFi syncs | https://raw.githubusercontent.com/c00se/whitelist/refs/heads/main/whitelist.txt |
| URL after the move (Q6.1 B) | https://raw.githubusercontent.com/c00se/unifi-lists/refs/heads/main/whitelist.txt, published by the blocklist build once `UNIFI_LISTS_TOKEN` is set. A push here starts that build (`.github/workflows/rebuild.yml`) |
| Policies | `E-00 Whitelist <zone>→External`, Allow, one per internal zone (13), placed directly above the blocklist policies E-03a/E-03b |

&nbsp;

## Adding a host

1. Add the hostname to `whitelist.txt`, one per line. `#` comments and blank lines are ignored.
2. To apply it now instead of within 24 h: wait about 5 minutes (GitHub's raw cache; after the move, also the blocklist build, about 5 minutes more), then in UniFi go to Settings → Networks → Network Lists → `DOM-WHITELIST` → **Update Now**.

&nbsp;

## Why it exists

UniFi's hostname block works by IP, so a blocked name on a shared CDN IP (Cloudflare, Fastly, Akamai, Apple, Google) blocks every site on that IP. Whitelisting any name on the same IP lets that IP through again. For example, `analytics.plex.tv` (blocked) shares IPs with `clients.plex.tv` (whitelisted), so Plex works.

The whitelist only allows an IP after a whitelisted name has resolved to it through the gateway. To find what to add when something breaks, look at the blocked flow (UniFi Insights → Flows, policy `E-03b`), note the destination IP, and whitelist a hostname that resolves to it.

The full setup (links, build, policy order): [c00se/blocklist README](https://github.com/c00se/blocklist#readme).
