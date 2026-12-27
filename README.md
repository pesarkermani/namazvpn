# NamazVPN Subscriptions — GitHub Mirror

Public mirror of the NamazVPN subscription lists and guide pages, for
users who cannot reach Cloudflare Workers (`*.workers.dev`) from their
network. The guide itself lives on the Cloudflare Worker:
https://guide.namazvpn.workers.dev/

## Client URLs (paste into your VPN app)

Base: `https://pesarkermani.github.io/namazvpn/`

- Main: `…/sub`
- Services: `…/gemini`, `…/grok`, `…/youtube`, `…/chatgpt`, `…/claude`,
  `…/copilot`, `…/netflix`, `…/spotify`, `…/primevideo`, `…/tiktok`,
  `…/muse`, `…/google`, `…/wikipedia`, `…/steam`
  (index page: `…/services/`)
- By protocol: `…/type/vless` (also `vmess`, `trojan`, `ss`, etc.)
- By country: `…/geoip/de` (two-letter country code, e.g. `ir`, `us`, `nl`, `tr`, etc.)
- Telegram proxy: `…/telegram-proxy`

Fallback CDN (same files, served by jsDelivr from this repo):

- `https://cdn.jsdelivr.net/gh/pesarkermani/namazvpn@main/sub`
