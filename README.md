# wisp relay for ro26

Self-hosted Wisp (WebSocket → TCP/UDP) relay for the ro26 Roblox Web Play host at
https://graphing.evanle.dev/ — replaces the public wss://wisp.mercurywork.shop/ relay
which school filters block.

## Deploy (Heroku)

1. Create a Heroku app (Python buildpack).
2. Connect this repo and deploy `main`.
3. The dyno listens on `$PORT` (WebSocket). Outbound UDP to Roblox is what the
   relay exists for; Heroku's HTTP router only handles the inbound side.
4. Point `sync.evanle.dev` at the app's Heroku hostname (CNAME), then set
   `DEFAULT_WISP = "wss://sync.evanle.dev/"` in ro26's `src/js/lib/settings.js`
   (or enter it in ro26 Settings).

`--limits` applies wisp-python's built-in rate limiting so the relay is not an
open proxy for abuse.
