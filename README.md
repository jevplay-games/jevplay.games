<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="jevplay.games by jevplay.games" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**jevplay.games** · [All repositories](https://github.com/jevplay-games) · [Contributing](https://github.com/jevplay-games/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/jevplay-games/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<p align="center"><img src="assets/banner.png" alt="The jevplay.games hub on a pink retro desktop with nine game chips, a launcher window, and Jev the pixel robot." width="100%"></p>

<div align="center">

# jevplay.games

</div>

<p align="center"><b>Nine games. Pick one. Play Jev.</b></p>

<p align="center">
  <img alt="Node 18 or newer" src="https://img.shields.io/badge/node-%E2%89%A518-F386A1?style=flat-square&labelColor=1E1E1E">
  <img alt="Zero runtime dependencies" src="https://img.shields.io/badge/runtime%20deps-0-DEDEDE?style=flat-square&labelColor=1E1E1E">
  <img alt="Nine games" src="https://img.shields.io/badge/games-9-F386A1?style=flat-square&labelColor=1E1E1E">
  <img alt="MIT licence" src="https://img.shields.io/badge/license-MIT-E551BA?style=flat-square&labelColor=1E1E1E">
</p>

<p align="center">
  <a href="https://jevplay.games">Live hub</a> · <a href="#run-locally">Run locally</a> · <a href="#how-the-hub-works">How it works</a> · <a href="#configuration">Config</a> · <a href="#godaddy-nodejs-hosting">Hosting</a> · <a href="DISCORD.md">Discord</a> · <a href="deploy/REDIRECTS.md">Rename cutover</a>
</p>

## About

jevplay.games is the front door for nine browser games played against Jev. It is a launcher: each card links to that game's own app on its own subdomain, such as `noul-who.jevplay.games`. The hub does not proxy game traffic. Every game stays a separate app with its own Discord application, secrets and origin checks, so nothing in the games changes.

The games are Tic-Tac-Typed, Choice Four, Typecheckers, Box Score, Noul Who, Typecrack, SafeSweep, Typedoku, and Slide Score. All nine are configured as Discord Activities. Only Tic-Tac-Typed has been verified launching inside Discord; the other eight use the same pattern and have not been launched there yet. See [Discord setup and status](DISCORD.md).

During the rename, a card whose game has a `legacySlug` links to that game's pre-rename host until the game cuts over. See the [rename runbook](deploy/REDIRECTS.md).

## Play

[Play the games at jevplay.games](https://jevplay.games).

## How to Play

Open the hub and choose a game card. The card opens that game's separate app. The catalog includes classic board games, deduction games, and puzzles. Game names, taglines, tags, and card art are listed in [`games.json`](games.json).

## Run Locally

The hub requires Node.js 18 or newer (`engines` in `package.json`) and has no npm runtime dependencies. It uses the native Node `http` module. Clone the repository, then run the commands from its directory:

```sh
git clone https://github.com/jevplay-games/jevplay.games.git
cd jevplay.games
npm test        # runs node --test tests/*.test.js
npm run build   # validates games.json and the shipped assets, prints each game's URL
npm start       # listens on PORT, default 3000, at 0.0.0.0
```

Open `http://localhost:3000`.

## Credits and Disclaimer

The hub and games are an independent jevplay.games project. Noul Who is not affiliated with or endorsed by the owners of Guess Who? Typecrack is not affiliated with or endorsed by the owners of Mastermind. Slide Score is not affiliated with or endorsed by the owners of 2048. Jev, System One, and TypeSafe are their respective owners' names. The pink, ink, and pixel-window styling is a nod to typesafe.ai; this is not an official TypeSafe AI publication.

The shared pink and ink stylesheet is [`public/brand/brand.css`](public/brand/brand.css). It uses self-hosted Inter and VT323 fonts under SIL OFL 1.1; license texts are in [`public/brand/OFL.txt`](public/brand/OFL.txt) and [`public/brand/OFL-VT323.txt`](public/brand/OFL-VT323.txt). The bundled Discord Embedded App SDK is described in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). The hub owns the shared stylesheet and [`public/brand/brand.js`](public/brand/brand.js), the shared header and menu: changes are copied byte for byte to the nine games and checked by hash as described in [`deploy/BRAND-RESYNC.md`](deploy/BRAND-RESYNC.md).

## Notes

### How the Hub Works

```mermaid
flowchart LR
  B[Browser or Discord Activity] -->|GET /| H[Hub: server.js]
  B -->|GET /api/games| H
  B -->|GET /api/status| H
  H -->|reads| J[games.json]
  H -->|probe, cached 60 s| G[Game subdomains<br/>slug.jevplay.games]
  B -->|card click| G
  classDef ink fill:#1E1E1E,stroke:#1E1E1E,color:#FEFEFE
  classDef pink fill:#F386A1,stroke:#1E1E1E,color:#1E1E1E
  classDef grey fill:#DEDEDE,stroke:#1E1E1E,color:#1E1E1E
  class B grey
  class H ink
  class J grey
  class G pink
```

`games.json` is the source of game names, slugs, taglines, and card art for the launcher and the art scripts. `/api/games` returns the catalog with each game's resolved URL. `/api/status` probes each game's origin server-side and caches results for 60 seconds. Any response below 500 counts as online, including the 403 that a game returns to a request with a foreign `Host`. `/api/activity/config` returns the Discord client ID, and `/healthz` reports hub health.

- Every page names its CSS, JS and icon links by content: `server.js` turns `/hub.css` in the HTML into `/hub.css?v=<hash of the file>` as it serves the page. The host lets browsers keep CSS, JS and icons for 31 days, so a changed file needs a new URL to reach a returning visitor. Keep plain paths in the HTML; there is nothing to bump by hand. A script that loads another script takes its path from a `data-` attribute in the page (see `data-activity-sdk` in `index.html`), so that is versioned too.
- `public/favicon.ico` (16, 32 and 48px) is drawn from `public/brand/icon.svg` by `node art/render-favicon.cjs`. Its link comes first and says `sizes="32x32"`, so browsers that can show the SVG icon still choose that one.
- If `/api/games` fails, the page keeps its load error with a retry button and turns search off.
- A missing page answers 404 with a branded page for browsers and `{"error":"not_found"}` for everything else, including every unknown `/api/` path.
- `public/site-tags.js` loads Google Tag Manager on `jevplay.games` and `www.jevplay.games`, never inside Discord. [Google Analytics](docs/GOOGLE-ANALYTICS.md) lists what is sent, and how to roll back.

The hub serves its landing page, terms, privacy page, CSS, JavaScript, and assets from `public/`. Its native Node HTTP server accepts GET and HEAD requests; other methods get `405`. Static files receive security headers; HTML opened with a Discord `frame_id` is frameable by Discord origins. The API routes and health route are also GET or HEAD only.

### Configuration

Add or rename games in `games.json`. Game URLs use `HUB_BASE_DOMAIN` (default `jevplay.games`) and `HUB_SCHEME` (default `https`), or per-game `GAME_URL_<SLUG>` overrides. See [`.env.example`](.env.example) for the variables.

While a row has `legacySlug`, the card points to `https://<legacySlug>.<HUB_BASE_DOMAIN>` so it continues to use the host that answers during the rename. A `GAME_URL_<NEW_SLUG>` override can switch one game early; for example, `GAME_URL_NOUL_WHO=https://noul-who.jevplay.games`. An override under the old slug is still honored while `legacySlug` remains. Once the new subdomain is live, remove `legacySlug` from that row. The [rename runbook](deploy/REDIRECTS.md) covers the Cloudflare 301s.

### GoDaddy Node.js Hosting

The app uses a root `package.json` with `build` and `start` scripts and reads its port from `PORT`. The deployment zip must be made by hand because `package.json` has no zip script. Upload the folder contents, not the enclosing folder; leave out `node_modules`, `.env`, and `art/`. The [GoDaddy upload guide](https://www.godaddy.com/help/upload-my-ai-generated-app-to-godaddy-nodejs-hosting-42987) says the zip must be under 100 MB and each upload is one app. The games deploy separately to their own subdomains; the hub never proxies them.

1. Run `npm test && npm run build`.
2. Zip the folder contents without `node_modules`, `.env`, or `art/`.
3. In GoDaddy Node.js Hosting, choose Upload ZIP, then Deploy, and check Runtime Logs on the preview URL.
4. Set `HUB_BASE_DOMAIN` and any `GAME_URL_*` values in Settings, then choose Publish Now.

The [GitHub Actions workflow](.github/workflows/deploy.yml) runs `npm test` on pull requests and on pushes to `main`. On a push to `main`, or a manual workflow run, it archives the committed tree with `git archive` and runs `scripts/godaddy-deploy.js`. That script uploads the archive through the GoDaddy Hosting API (`https://api.godaddy.com/v1/hosting`), waits for the import, and deploys it to the app named by `GODADDY_APP_ID`, which defaults to `NODEJS-0n4hbgyu3g`. A failed test, import or build stops the run and leaves the live app unchanged.

- Repository secret `GODADDY_PAT`: a GoDaddy Personal Access Token with `hosting.application:read`, `hosting.source:write` and `hosting.deployment:execute`. Without it the deploy step is skipped with a warning.
- Optional repository variable `GODADDY_APP_ID` overrides the target app. API IDs carry the `NODEJS-` prefix.
- Runtime configuration is not in the zip: keep it under the app's **Settings → Secrets** (Preview and Publish) in GoDaddy.
- Manual deploy: put `GODADDY_APP_ID` and `GODADDY_PAT` in `.env`, then run `git archive --format=zip -o deploy.zip HEAD && npm run deploy:godaddy -- deploy.zip`.

### Repository Layout

| Path | What it is |
| --- | --- |
| `server.js` | The hub: static files, `/api/games`, `/api/status`, `/api/activity/config`, `/healthz` |
| `lib/catalog.js` | Loads and validates `games.json`, resolves each game's URL |
| `games.json` | The nine games: slug, legacy slug, name, tagline, tags, Discord app ID, card art |
| `public/` | Landing page, terms, privacy, the 404 page, `hub.css`, `hub.js`, `frame.js` (keeps same-site links working inside Discord), `site-tags.js` |
| `public/brand/` | Shared `brand.css`, fonts and their licences, icons, card art, hosted social cards |
| `art/` | Art pipeline (emblems, Discord art, icons); not shipped |
| `deploy/` | Rename cutover runbook, brand.css re-sync procedure (`BRAND-RESYNC.md`), Train compose for SafeSweep and Typedoku |
| `tests/` | `node --test` suite |

### Contributing

Run `npm test` and `npm run build` before opening a pull request. Keep `brand.css` and `brand.js` byte-identical across the ten repos: change them here, copy them out, compare hashes. Write the opponent as **Jev** and the brand as **jevplay.games**.

## License

This project is licensed under the [MIT License](LICENSE). The vendored fonts and Discord SDK have their own notices in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

<p align="center"><sub>A jevplay.games project · Steward: CompleteTech LLC · MIT licensed<br>Not an official TypeSafe AI publication; the pink, ink and pixel-window styling is a nod to typesafe.ai. Jev, System One and TypeSafe are their respective owners' names.</sub></p>

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
