# Google Analytics

The live hub counts visits and choices with Google Analytics 4, loaded through Google Tag Manager.

| | |
|---|---|
| Container | `GTM-PK3C7KPB`, shared by jevplay.games and its nine games. The only place it is set here is `CONTAINER_ID` in `public/site-tags.js` |
| GA4 stream | `G-19T2RGVVGZ`, set in the container |
| Runs on | `jevplay.games` and `www.jevplay.games`, on every page including the 404 page. Localhost, other hostnames and the Discord Activity (`frame_id` in the address) load nothing |
| Policy | `HEADERS` in `server.js` adds the Google hosts to the Content-Security-Policy. `ACTIVITY_CSP`, for pages opened inside Discord, does not |

## Privacy

- Consent defaults are set before the container loads. Advertising signals are denied everywhere. `analytics_storage` is denied in the 27 EU states, Iceland, Liechtenstein, Norway, the UK and Switzerland, and granted elsewhere. There is no consent banner.
- The page address is reported as origin, path and `utm_*` parameters. The referrer is reduced to its origin, or to origin and path when it is this site.
- Never send typed text, names, Discord IDs or tokens. Push events only through `track()` in `public/hub.js`.
- There is no `<noscript>` frame: the launcher needs JavaScript, and the frame would skip the hostname and Discord rules.
- `public/privacy.html` says what is counted. Keep it true when this changes.

## Events

Every push sets every parameter key the ten sites share, `undefined` where unused, because data layer values persist between pushes. `game_name` is always `hub`.

| Event | When | Parameters |
|---|---|---|
| `page_view` | Page load, sent once by the Google tag | |
| `select_content` | A game's Play link is followed | `game_name`, `content_type` = `game`, `content_id` = the game's `slug` in `games.json` |
| `select_content` | A tag other than All is chosen and was not already pressed | `game_name`, `content_type` = `tag`, `content_id` = the tag |
| `search` | 1.5 seconds after typing stops, once per text until the field is emptied | `results_count` |

`content_id` is the new slug (`tic-tac-typed`), while each game reports `game_name` as the first label of its current hostname (`tic-tac-toe`, the `legacySlug`). A search is not counted if the visitor leaves within 1.5 seconds. Add to Discord and GitHub links have no event here.

`tests/hub.test.js` covers the loader, the policy and the events without contacting Google.

## Live app and rollback

The hub is not a Cloudflare Worker. It is the GoDaddy Node.js Hosting app `NODEJS-0n4hbgyu3g`. The version before Google Analytics is commit `590c949`. To go back, with `GODADDY_APP_ID` and `GODADDY_PAT` in `.env`:

```sh
git archive --format=zip -o rollback-590c949.zip 590c949
npm run deploy:godaddy -- rollback-590c949.zip
```

The script uploads to the preview, then its deployment step publishes that to the live app ([GoDaddy's guide](https://developer.godaddy.com/en/docs/api-users/hosting/workflows/deploy-nodejs-app)). Afterwards, check both `https://jevplay.games/` and `https://www.jevplay.games/`: this version links `/site-tags.js` and its Content-Security-Policy names `www.googletagmanager.com`; `590c949` does neither. If they have not changed, use **Publish Now** in the GoDaddy dashboard.

To stop only the analytics, remove the `site-tags.js` line from the four pages in `public/` and deploy. Update the privacy page in the same change.
