# JP TTV ad Block — update channel

Auto-update hosting for the personal Firefox extension **JP TTV ad Block**.
This repository holds **no source code** — only the signed release builds and the Firefox update manifest.

| What | Where |
|---|---|
| Update manifest (used by Firefox `update_url`) | [`updates.json`](updates.json) |
| Signed extension build | [Releases](../../releases) |

- Add-on id: `jp-ttv-ad-block@jp-aben.github.io`
- Install/update: `about:addons` → gear ⚙ → **Install Add-on From File…** for the first install; Firefox picks up newer versions from `updates.json` automatically.
- Twitch logic: [TwitchAdSolutions (vaft)](https://github.com/Helli24/TwitchAdSolutions) v68.23.1 (MIT).
