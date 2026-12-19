# ViceSave — modifications from Save Garage

**ViceSave — GTA 6 Save Editor** is a modified, unofficial version of **Save Garage** by NotHGM.
Made by **CoronaSend**. It is not made, checked, sponsored or endorsed by NotHGM, and it is not an
official Save Garage release.

Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage)

Save Garage is free software under the GNU GPL v3, with the additional terms in the upstream `NOTICE` file. Those
terms are kept unchanged in this repository. This file records what ViceSave changes, as the updated `NOTICE` asked
of modified versions from 30 November 2026.

## What is different in ViceSave

- **Identity and look:** renamed to *ViceSave - GTA 6 Save Editor*, made by *CoronaSend*; new wordmark, icon and
  page title; a **Ocean Drive / Miami Tide** **CoronaDeck-style shell** (`ui/deck.css`, `ui/deck.js`) with a full-height
  left rail for the workflow steps and deck tools, a compact header band, a live *Session Deck* detail panel and footer
  key hints. The palette deliberately moves away from Save Garage's blue-hour indigo + magenta→coral→tangerine sunset:
  deep teal-lagoon canvas with layered aqua/pink glows and a diagonal tide pattern, ocean-glass cards, an aqua → mint →
  lagoon-blue action light, flamingo-pink highlights and sunset gold for projected/projected-style values; dark and light
  themes, colour-vision modes and text sizes all keep working through the token overrides. New Ocean Drive wordmark/favicon
  and `assets/vicesave-icon.ico/.png`. The page's rendered sentences show "ViceSave"; legal and credit surfaces keep the
  original wording and attribution.
- **Native desktop window:** `engine/vicesave_shell.py` opens the local engine in a pywebview WebView2 desktop window
  (title *ViceSave - GTA 6 Save Editor*, persistent WebView2 profile in `<DATA>/webview`); packaged builds and the source
  launcher use it instead of a browser, closing the window shuts the engine down, and `VICESAVE_BROWSER=1` remains a debug
  fallback. `requirements.txt` adds `pywebview` for Windows and `scripts/build_windows.bat` bundles webview/pythonnet/clr
  plus the window icon. `tests/test_vicesave_shell.py` covers the window launch and packaged wiring.
- **Required update to ViceSave 2.2 preview:** ViceSave 1.x is retired and its page is replaced by a blocking Ocean Drive
  **Update to ViceSave 2.2 preview** gate (`ui/v2-required.js`, `ui/v2-required.css`, loaded before the old page scripts):
  the old page cannot be used, and **Update to ViceSave 2.2 preview** calls `POST /api/v2/update` (`engine/v2update.py`)
  to find an installed `ViceSave 2.2` (`ViceSave2.exe`) next to ViceSave 1.x, or safely unpack the bundled
  `ViceSave2-2.2.0-preview.6-windows-x64.zip` release beside it (an older `ViceSave 2.0` install is ignored), then
  starts ViceSave 2.2 preview and closes the old window. An optional `v2UpdateUrl`/`v2UpdateSha256` in `config.json` lets
  the button download the release from the fork's own GitHub release feed. Saves, backups, pairing and the old data folder
  are untouched; ViceSave 2.2 keeps its own data folder and reuses the old pairing. The public `v1.63.1-update-gate`
  release re-packs ViceSave 1.63.1 with this gate and bundles the preview.6 release zip at the top of the v1 zip. CoronaSend's own **ViceSave
  Discord** link (`https://discord.gg/amkhBfTnr6`) is shown on the update gate and in the Credits support card, opened
  through the native shell's allow-list (`engine/vicesave_shell.py`: `DISCORD_HOSTS`); the upstream Discord removal
  stays in place for Save Garage's own links.
- **Own-brand community link:** CoronaSend's **ViceSave Discord** (`https://discord.gg/amkhBfTnr6`) is linked in v2
  Settings/footer and in the v1 support card/update gate; the native shell allow-lists `discord.gg`/`discord.com` hosts
  in `engine/vicesave_shell.py` beside PayPal. Upstream Save Garage Discord links are still removed by the v1 scrubber.
- **Optional own-brand support card:** the Credits view opens with a **Support ViceSave** card (optional PayPal tip link
  to `https://paypal.me/CoronaSend` and a locally generated QR `ui/art/paypal-qr.png`), a footer **Support** link and a
  Deck rail heart tool. It is clearly CoronaSend's own request (`Tips go to CoronaSend, ViceSave's developer`), unlocks
  nothing, and never uses the original project's names or support links. In the native window, the PayPal button asks
  the shell JS API to open only allow-listed `https://` PayPal hosts in the system browser; a normal browser uses the
  link directly.
- **Inner-view Ocean Drive reskin:** `ui/styles.css` no longer carries the old Save Garage indigo/coral/magenta literals
  (selection borders, glows, scrims, mission skies and cards are remapped to teal/aqua/pink); the Teleport map
  (`ui/map3d/map3d.css`) uses Ocean Drive variables (deep-teal panels, aqua active controls, new marker colours); the
  shell overrides the old sunset glow/scrim tokens (`--sg-glow-sunset`, `--sg-glow-filter-sunset`, `--sg-glow-horizon`,
  `--sg-scrim-start/end`). Section headers use a proper title/description grid instead of sitting inline, the Wardrobe
  landing and Garage sub-tabs use responsive auto-fit cards so labels never break mid-word, and mission chapter art,
  selected stops/cards and the Teleport frame use the aqua glow. `ui/mm-studio*.css` and `ui/wardrobe/builder.css` old
  palette literals were remapped too. Runtime `scrubClaims` (`ui/deck.js`) removes the upstream testing claims and
  "turn on Experimental options" directions from every rendered description, note, tooltip and title too (not only
  strings that mention the old brand). Credits descriptions are ViceSave-branded too; the only upstream wording left
  in the UI is a minimal **Licence and attribution** block in Credits (`[data-vs-keep]`, with the required modified/
  unofficial notice and exact "Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage)" line) and the
  footer's required legal line. `NOTICE`, `LICENSE`, `README.md`, `MODIFICATIONS.md` and `CREDITS.md` keep the full
  upstream notices as the licence requires. Tests: `test_garlichub.py` checks the scrub rule, palette cleanup and
  responsive layouts; a Playwright/Edge 1440px sweep of every Edit tab found no old claims or old palette colours left
  visible, and a Credits scan leaves only the minimal legal attribution block.
- **Final UI cleanup:** remaining Discord copy and links are gone from the rendered UI and from the Help/Quick find
  source (`ui/app.js`): the Saved outfits Discord showcase link, Help's Join Discord button, the upstream Support
  help group and the "What does Experimental mean?" question were removed, shared-save steps and error text no longer
  name Discord, and Quick find no longer indexes Discord/Experimental/testing words or promotes the dead Experimental
  starter. `scrubClaims` now cuts sentences only at real sentence ends (`(?<=[.!?])(?=\s|$)`), so periods inside gun
  names such as `H&L.38` no longer let a "Tested on…" clause survive, and it runs over every text node including
  closed `<details>` folds via the loose `CLAIM_ANY` pre-check and periodic sweep. A Playwright/Edge pass over every
  Edit tab, Help, Credits and Quick find now reports zero old-brand, Discord or testing/Experimental text outside the
  required Credits legal block. Further polish: elements left empty by claim scrubbing (blank bullets or note
  paragraphs in NPC swap, Body sliders, Ammo, Garage, Barber and the Car Editor Studio) are removed by
  `dropEmptyBlock` in `ui/deck.js` while live status placeholders stay; the narrow-desktop rail (<=1180px) fits its
  tool buttons and footer inside 186px; Quick find's "Make Bulletproof" entry targets its real label and the dialog
  copy is ViceSave-branded at source; and the 3D Wardrobe toggle reads as a ViceSave preview instead of the old
  "isn't finished yet" note. Quick find also closes reliably on Escape (the search field's native Escape handling could
  leave the dialog open), and the local-save edit → Save edits flow was exercised end to end on an isolated copy.
  The Edit step's recovered-draft banner (`.sv3-keep`, inserted before `<main>` by `app.js`) now spans the deck grid
  (`html.vs-deck .vd-cols > .sv3-keep { grid-column: 1 / -1; }`), so recovering unsaved changes after a restart no
  longer pushes main and the Session Deck into swapped columns; the banner is restyled to Ocean Drive glass.
- **Plain-language status system and Send back throttle UX:** a shared status model (`ui/vice-status.js`, loaded before
  `deck.js` and `app.js`, exposed as `window.ViceStatus`) turns engine state into one answer for every step: **what is
  happening now, why, do this now, what is safe**, plus a step-by-step flow and optional live timer. It covers Send back
  (queued/key gate/PS5 connected/transferring/done/failures), Download (connecting, power button, copying, decrypting,
  errors), Pairing, Sign in (waiting/cooling), Save edits / Undo edits / recover / re-pack and the background decrypt
  retry states. `ui/app.js` renders it as one Ocean Drive status panel at the top of the active step (`viceStatusPanel` /
  `viceProcessPanel`, `.vs-status` in `ui/deck.css`) with states for ready, working, waiting, throttled, failed and done;
  the Send back variant keeps **Priority detected** / **Free queue · no Priority** / **Priority not checked yet** in the
  badge and says **Free queue busy** (or the exact reason: rate limit, pause, closed queue, no workers, unreachable, own
  helper) when keys are blocked. The panel uses `state.garlic.priority` / `prioritySource`, `state.keyService`,
  `state.garlicHealth` and `state.job.keyGate`, and includes a live `m:ss` countdown (`data-vs-key-countdown`) for
  `keyService.seconds` / `job.keyGate.seconds` when GarlicSaves gives a retry time, or a Waiting pulse when it gives none;
  a once-a-second in-place ticker (`vsTickCountdowns`, `setTimeout` chain, no `setInterval`) refreshes every timer
  including the Session Deck mirror. The Session Deck (`ui/deck.js`) renders the same model in its own compact status
  card and uses plain stage names instead of raw engine codes.
  Send back clarity: the delete/send setup steps now hide while a send is running, while keys are blocked, or before the
  checks are done, so they no longer conflict with "don't start Data Transfer yet"; duplicate job-box headings/stages and
  the pre-send checklist hide while the status panel is present; `keyBusyCard` and `keyGateBox` are folded under
  "GarlicSaves key service details" / "GarlicSaves wait details"; problem cards for failures that the status model
  explains are folded under "Full error details and help" (except cards with their own required fix button such as
  Sign in again or End it and try again); and a "How Send back works" fold walks through the four stages. **Send save to
  PS5** and **Send it again** show locked/countdown labels (`Send · locked · retry in 0:36`), problem-card retry buttons
  (`upload`, `upload-ipv4`, `reach-out-send`, `end-send-tool`) and wait-help retry buttons stay disabled while
  `keyBlock(st)` is active, and the `/api/upload*` click handlers keep the same guard. Recovery copy covers
  `send_keys_late` / `key_timeout` (including the PS5's NW-102254-4 screen: back out to Data Transfer, wait for the timer,
  Send it again, then start Data Transfer only when ViceSave asks), rate limits, busy/closed queues, refused sign-in,
  save still on the PS5, Console Settings ticked, network/firewall failures, incomplete backup, download/pair failures and
  saving failures. Tests: `tests/test_vicesave_send_ux.py` (static wiring, Ocean Drive styles, Node tests of the shared
  status model and countdown ticker); `tests/test_encfirst_157.py`'s old Send-it-again exception check was updated.
- **Persistent scrubbed diagnostics log:** `engine/app.py` now writes `<DATA>/vicesave.log` (rotating once at 1 MiB to
  `vicesave.log.1`) with timestamped `[app]`, `[job]`, `[error]`, `[slow]` and `[ui]` lines: startup/environment,
  engine listening, job stages and decrypt/retry lines, job failures/tracebacks, internal request errors, slow-answer
  reports and uncaught page errors (`POST /api/client-log`). Every line goes through `scrub()`, so the data folder,
  home folder, user names and PS5 console IDs never land in the file; write errors are swallowed. New endpoints:
  `GET /api/vicesave-log` (JSON meta + text), `?meta=1`, `?download=1` (`vicesave.log` attachment),
  `POST /api/vicesave-log/clear`; all are restricted to this computer (`_local_only`) and clear writes one "Log cleared"
  line. The Session Deck has **Copy log** / **Export log** buttons and shows the log file path; the ViceSave Deck
  Settings tab has a **Diagnostics log** card with the path, size, Copy log, Export log and Clear log. Tests:
  `tests/test_vicesave_log.py`.
- **Deep cleanup of the original tool's UX:** the upstream masthead artwork is replaced by a ViceSave gradient/grid
  header; the Join Discord, Support and VIP pills/links, tip jar, support nudge/dialog, the "Supporting Save Garage"
  help group, the upstream "See this step on savegarage.dev" guide links, the community page, the old update pill/
  prompt, and external Discord/savegarage.dev/six.mics.dev links are hidden or removed from the page (runtime cleanup
  in `ui/deck.js`: `cleanViceSave`/`CLEAN_OUT`; seeded in `ui/index.html`). Help, Credits, dialogs and editor cards
  are re-skinned in `ui/deck.css`; runtime text and native `confirm`/`alert`/`prompt` messages rebrand
  `Save Garage`/`SaveGarage`/`savegarage.dev` to ViceSave outside legal attribution and credits. The standalone error
  page (`ui/boot-check.js`, no upstream download links, ViceSave wording), the wardrobe share card/text and demo URL
  (`ui/wardrobe/share.js`), map share link (`ui/map3d/map3d.js`), platform picker paragraph and wardrobe UI strings
  were cleaned at the source too. `NOTICE`/`LICENSE`, the footer attribution line and the credits view are kept for
  GPL compliance.
- **Explicit save-slot chooser:** a download with more than one story save no longer auto-opens the first slot on the
  Edit step. It shows a **Choose a save to edit** screen with a card per save (slot badge + `SARC`/`memory.dat` id,
  mission title, custom name/note, saved time + Newest, Edited badge, decrypt progress or failure state, and the
  Autosave warning), manual saves first and the Autosave last. Picking a card opens that save (running its on-demand
  decryption if needed); the pick is remembered for that download in the tab across reloads (`vicesave-save-pick` in
  `sessionStorage`). Single-save downloads, Xbox's own flow, and recovered/returned saves still open directly, and the
  Edit home's save row / **Change save** still switch saves. Styles live in `ui/deck.css` (`.vs-pick-*`, `.vs-save-card`).
- **First-run welcome and preferences:** a one-time ViceSave welcome card on first open (three edit lanes + direct
  Deck button; remembered in this browser), a Deck Settings → **ViceSave preferences** card with a manual Motion
  switch (`vicesave-motion` in localStorage; off disables the boot curtain, scanline and deck animations), and a
  **Generate token** button for the self-hosted relay form. Long-form “Not tested on a PS5 yet” disclaimers are
  scrubbed from rendered descriptions.
- **CoronaDeck extras in the shell:** a brief start-up curtain (`#vd-boot`), live header clock chip, rail step-progress
  meter, animated signal bars, pointer-tracked glow and scanline on the Session Deck, Quick find / Refresh pills in
  the detail panel, a glass bottom HUD for pending edits and toasts, a redesigned command-palette dialog
  (`#find-dialog`), and deeper reskins of the editor section bar, Money editor cards, and full-screen wardrobe shell.
- **Self-hosted ViceSave Relay:** `engine/vicesaverelay.py` — our own signed HTTP relay (HMAC-SHA256, 90 s window)
  around a PS5 helper's key and job ports, runnable on the LAN (`python engine/vicesaverelay.py --worker <IP>`), plus
  the LocalWorker-compatible `RelayBackend` client. `engine/app.py` accepts `config.json`
  `"ownRelay": {"url", "token", "use"}` (taking precedence over the local `worker` setting), exposes
  `GET /api/ownrelay`, `POST /api/ownrelay/settings`, `POST /api/ownrelay/test`, and adds `relay` to the hub state.
  The ViceSave Deck's Settings tab has a **ViceSave Relay · self-hosted** card to test, save/use or switch off a relay
  (token masked, never returned). Tests: `tests/test_vicesaverelay.py`.
- **ViceSave Deck (GarlicSaves Hub):** `engine/garlichub.py`, `GET /api/garlic/hub`, `POST /api/garlic/hub/clear`,
  `ui/garlic-hub.js`, `ui/garlic-hub.css` and `tests/test_garlichub.py`: a 3-column deck (rail, content, detail)
  showing the GarlicSaves account/Priority status, live public service stats and request health, rate limits, the
  current job, a locally kept history of finished jobs (`<DATA>/garlic-history.jsonl`, at most 100 entries, scrubbed
  log lines only) and the current relay/worker settings, with `#garlic-hub` deep link and keyboard shortcuts.
  Working actions: Refresh / Refresh stats now (`GET /api/garlic/hub?refresh=1`, ignoring the stats cache and
  backoff), Re-check account now (`POST /api/garlic/hub/account-check`), Cancel job (existing `POST /api/cancel`, on
  the current-job card while a job runs), Copy report (client-side plain-text report of the selected job or session),
  Clear history and Go to the Sign in step. `engine/garlicstats.py`'s `Stats.get` gained the optional `force` flag.
- **Documentation and launcher:** the /api/garlic/hub section in `docs/API.md`, this file, the ViceSave header at the
  top of `README.md`, and `Start ViceSave.bat` to launch the engine from this checkout in the native ViceSave window.
- **Decrypt resilience:** a background decrypt that fails on a transient connection/service stall (`garlic_unreachable`,
  `garlic_unavailable`, `backup_unreachable`, `garlic_redirected`, `tls_revocation_check`) keeps the downloaded
  encrypted save and retries itself up to three times (8 s, 30 s, 120 s; `AUTO_RETRY_DELAYS` in `engine/app.py`),
  exposing `decryptError.autoRetry/retryAt` so the page says it is retrying automatically; a manual Try again resets the
  budget. A download whose decrypt phase stalls schedules a retry of the kept files without reconnecting to the PS5
  via the existing `job_retry_decrypt` path (`AUTO_JOB_RETRY`, delays 10 s / 45 s / 180 s, up to three tries). The
  Session Deck shows decrypt state (queued/running/stalled/failed) plus a **Retry decrypt** button calling
  `POST /api/decrypt-slot`; the save chooser and open-save panel show the stalled/auto-retry note. Tests:
  `tests/test_vicesave_shell.py`.
- **Less wasted decrypting:** the save chooser means a multi-save download has no auto-opened slot, so `job_download`
  now only prefetches when there is one story save; multi-save downloads decrypt the save the player actually picks,
  avoiding an extra GarlicSaves job and queue slot. (Still one decrypt per save opened; GarlicSaves' own service/queue
  speed is outside the app.)
- **Secret protection and packaging:** `engine/dpapi.py` protects `garlicSaves.key` and `ownRelay.token` in
  `config.json` with Windows DPAPI (`dpapi:` base64 values, transparently decrypted on read; other systems keep the
  owner-only file as before). `tests/test_dpapi.py` covers the round-trip and encrypted-on-disk check.
  `scripts/build_windows.bat` now builds `build_out\dist\ViceSave\ViceSave.exe` with the new
  `assets/vicesave-icon.ico` (and `assets/vicesave-icon.png`), includes `MODIFICATIONS.md`, and bundles the new engine
  modules; `BUILDING.md` documents source and packaged runs.
- **Old-tool tells removed from the page:** all "Experimental options" switches, bars and lists (the option sets
  are enabled by default in this browser instead, while their switches are hidden), every ".exp-mark"/"Experimental"
  tag, "Tested on …"/"Not tested yet" badges, "Proven on PS5/Xbox" and "Confirmed by players" tags, group headings
  and filter chips (the remaining filters are All / Story characters / Other people), and the "Untested:" small
  labels are hidden or removed at runtime (`ui/deck.css`, `ui/deck.js`). The "Find a feature" label is shown as
  "Quick find".
- **Offline-first assets and updates:** `engine/models3d.py` no longer defaults to NotHGM's 3D asset host
  (`DEFAULT_ASSETS = ''`), so the 3D views use their bundled/local fallbacks and the Teleport map uses its local map
  data (`ui/map/`) instead of fetching satellite tiles from `savegarage.dev`; the page CSP drops the old Discord/assets
  origins. `engine/updater.py` has upstream Save Garage release checks off by default (`SAVEGARAGE_UPDATE_REPO` can
  name a fork's own release feed if one exists). Local `config.json` `models3d.assetsBase` still works for anyone who
  hosts their own asset copy.
- **Engine identity and startup:** GarlicSaves' device sign-in now names this installation **ViceSave**
  (`engine/garlic.py` `DEVICE_NAME`), the PS5 Data Transfer entry is **ViceSave Pairing** / **ViceSave**
  (`vendor/poc/dt_pair.py` `HOST_NAME`, `engine/app.py` `DT_HOST_NAME`, `vendor/poc/dt_source.py` default), and exported
  progress JSON names the app **ViceSave** (`engine/progexport.py`).
  `already_running()` in `engine/app.py` now does a 0.25 s TCP pre-check before its HTTP check, so a closed port on
  Windows no longer costs the whole 2 s urllib timeout at every start (measured from source on this machine: ready in
  ~1.05 s instead of ~3.9 s).
- **ViceSave 2.0 separate shell and data folder (`v2/`, fork-only):** a React/TypeScript/Vite frontend in `v2/`
  (not derived from `ui/`) is bundled as `v2web/` by `scripts/build_windows_v2.bat`; packaged `ViceSave2.exe` uses
  its own data folder (`%LOCALAPPDATA%\ViceSave2`) and port `7284` beside ViceSave 1.x. When that folder has no PS5
  pairing, `engine/app.py` reuses the 32-byte pairing ViceSave 1.x already saved in `%LOCALAPPDATA%\SaveGarage\consoles`
  for the same console and firmware, so upgrading does not need Pairing through GarlicSaves again; **Forget pairing**
  leaves a marker so the old copy is not imported back. All v2 routes use the existing engine API; the v2 page covers
  Money, Ammo, Wardrobe (bulk/single adds, saved outfits, cleanup tools), Stats, Weapons (adds, variants, parts and
  cleanup), Garage (vehicles, plates, mod shop and liveries, condition, bulletproof, paint finishes, trunks, owners,
  moves, removals, replacements, properties, trackers and cleanup), Completion, History/local files, cloud check and
  Settings. The v2 build reports display version 2.0.0 in its window, page and startup log while keeping the engine's
  upstream protocol version.
- **ViceSave 2.1 preview Phase 0 stability (`v2/`, fork-only):** the v2 page now reports UI version
  `2.1.0-preview.1` (engine display version stays 2.0.0) and adds a React error boundary with a scrubbed crash report
  posted to the existing local `/api/client-log` route, dependency-free runtime response guards (`v2/src/lib/guards.ts`)
  that turn malformed engine responses into friendly `bad_response` errors, adaptive state polling
  (`v2/src/lib/polling.ts`) with failure backoff, hidden-window pause and focus/reconnect refresh, a single-action
  mutex, and a Settings → Diagnostics panel using the existing `/api/vicesave-log`, `/api/vicesave-log/clear`,
  `/api/garlic/stats` and `/api/key-check` routes. No engine routes were added or changed for Phase 0; diagnostics
  remain local in `%LOCALAPPDATA%\ViceSave2\vicesave.log`.
- **ViceSave 2.1 preview Phase 1 speed and UX (`v2/`, fork-only):** lazy-loaded workflow views, heavy Edit tabs,
  Settings, command palette and Session status chunk; IndexedDB-backed persistent resource cache
  (`vicesave2-cache-v1`, holding only `GET /api/items/catalog`, `/api/items` and `/api/garage` responses) with
  stale-while-revalidate and in-flight dedupe; virtualized All Stats / Wardrobe picker / weapon-part lists with a
  prebuilt stat search index; command palette 2.0 searching saves, catalogue items/weapons, stats and vehicles,
  running recipes and remembering recent picks; expandable job center dock with task log and completion/failure
  summary strip; in-app Back/Forward navigation with scroll restoration; focus-trapping dialogs, skip link and
  heading/name accessibility fixes; drag-and-drop of a decrypted save file (up to 32 MB) onto the window via the
  existing `POST /api/local-open` route. No new engine routes were added; cache data stays in the local WebView
  profile. UI version label is `2.1.0-preview.2`.
- **ViceSave 2.1 preview Phase 2 sound, updates and native shell (`v2/`, `engine/`, fork-only):** opt-in, dependency-free
  Web Audio sound effects with persisted toggle/volume (off by default, silent while hidden, no audio assets);
  own-app updater `engine/vicesave_update.py` + loopback-only routes `/api/vicesave-update` (state),
  `/api/vicesave-update/check`, `/api/vicesave-update/settings`, `/api/vicesave-update/download`,
  `/api/vicesave-update/install` that check `CoronaMods/ViceSave` GitHub releases on stable/beta channels, verify the
  Windows zip against `SHA256SUMS.txt`, stage it under `%LOCALAPPDATA%\ViceSave2\updates` and (packaged Windows build)
  launch a generated PowerShell swap helper before restarting; updater state stays in
  `%LOCALAPPDATA%\ViceSave2\update-state.json`. `engine/vicesave_shell.py` now restores/persists window size and
  position (`window-bounds.json`), confirms closing while an engine job is running, and allow-lists only
  `https://github.com/CoronaMods/ViceSave/...` release pages in addition to PayPal and its own Discord hosts. PyInstaller
  scripts bundle `vicesave_update`; UI version label is `2.1.0-preview.3`.
- **ViceSave 2.1 preview Phase 3 feature completion (`v2/`, fork-only):** new Edit "Progress" tab using the existing
  read-only `/api/missions` and `/api/progress-export` routes (story mission list with search/chapter/status filters,
  up-next and progress metrics, mission notes, JSON/CSV download and copy export); read-only Compare saves dialog
  (money, ammo, featured stats and weapons carried); Copy edits to other saves with `/api/copy-edits` preview and a
  single `/api/patch-many` apply job (shared payload builder with Save edits, per-save skipped reasons, drafts cleared
  for copied saves); History search, favourites, local tags (`vicesave2-history-prefs`), tag/favourites filters,
  batch download delete and duplicate-name detection for local save files. No engine routes were added in Phase 3.
  **ViceSave 2.1.0 final release:** the four phases ship together under UI version label `2.1.0` (preview builds were
  labelled `2.1.0-preview.1` through `2.1.0-preview.4`); the engine display version remains 2.0.0. Live PS5 round-trip
  validation remains pending (see `v2/LIVE-TEST-CHECKLIST.md`); the new update/UI features are additive frontend work
  and do not change the engine's save-writing or transfer code.
- **ViceSave 2.2 preview feature pack (`v2/`, `engine/` version strings only, fork-only):** UI version label
  `2.2.0-preview.1` (window/page title “ViceSave 2.2”, welcome tour and release notes updated; engine save-writing code
  unchanged, only `APP_VERSION`/window title strings bumped). New frontend features use existing engine routes:
  - ViceSave Postcard (`v2/src/lib/postcard.ts`, `PostcardModal.tsx`): local spoiler-safe SVG/PNG/text share card drawn in
    the window (nothing uploaded).
  - Save Doctor Health tab (`v2/src/lib/health.ts`, `edit/HealthPanel.tsx`): read-only aggregation of `/api/items`
    (`invRepair`, `salonReport`, `variantStates`, `removable`, `slots`), `/api/wardrobe-check`, `/api/completion/reapply`,
    `/api/garage` and `/api/cloud-check`; actions either stage existing weapon-fix drafts, jump tabs, or confirm before
    running `/api/patch` `{fixInventory}` / `/api/cloud-fix` jobs.
  - Completion Coach, Collectibles Radar and Trophy Planner (`v2/src/lib/coach.ts`, `edit/ProgressPanel.tsx`) from
    `/api/progress-export?format=json` and `/api/trophies`, with a spoiler-safe toggle.
  - Shareable Edit Packs (`v2/src/lib/presetPack.ts`, `EditPackModal.tsx`): `.vicepack.json` draft-plan export/import
    with validation, summary preview and undoable merge; never contains save data.
  - Save Time Machine (`v2/src/lib/timeline.ts`, `HistoryView.tsx`): chronological timeline of local downloads, recovery
    copies, local files and other PS5 downloads.
  - Garage Blueprints tab (`v2/src/lib/blueprints.ts`, `edit/BlueprintsPanel.tsx`): build presets via
    `/api/garage/buildpresets` + `/api/garage/buildpreset-preview` staged as existing Mod shop/paint-finish drafts;
    SGV2 share codes via `/api/garage/share`; import preview via `/api/garage/import` staged as a new `garageShared`
    draft payload (`garage.shared`, experimental, parks in the first free spot).
  - Character Look Studio tab (`v2/src/lib/looks.ts`, `edit/LookStudioPanel.tsx`): hand-made looks from `/api/items`
    `charLooks` plus generated looks from `/api/charlooks/presets`, staged as a new `charLooks` draft payload
    (`charLooks` edit, experimental).
  - Ease of use: `?` shortcut cheat sheet (`ShortcutsModal.tsx` + palette action), Alt+[ / Alt+] save switching in the
    Edit workspace, new unit tests (`postcard`, `presetPack`, `health`, `coach`, `timeline`, `blueprints`, `looks`).
    Preview verified with the mock engine and Lighthouse; live PS5 round-trip validation remains pending.
- **ViceSave 2.2 preview follow-up fixes (`v2/`, `engine/app.py` version string):**
  - **Save baseline merge (`v2/src/lib/baseline.ts`, `EditView.tsx`):** the engine applies every `/api/patch` to the
    original save, so previously saved edits (`slot.applied`) are now converted to draft shapes and merged with the new
    drafts on every Save edits (and Copy edits preview). Earlier saved edits are preserved across saves; new drafts
    override the same target; original snapshot values (money/ammo/stats value, plate `from`) are kept; rows reverted to
    their original value are dropped; applied parts without a v2 draft UI (`fixInventory`, extra completion/garage keys,
    unmodelled look/model data, world/raw) are carried over. The save bar notes how many earlier saved edits are kept.
  - **Max all ammo bar** in `AmmoPanel.tsx` + `v2/src/lib/ammo.ts`: fills every existing ammo row to its limit in one
    undoable batch and resets ammo drafts; 2.1.0's local Desktop copy also received this UI update.
  - **Character Swap tab** (`v2/src/lib/looks.ts`, `edit/LookStudioPanel.tsx`): the Looks tab is now Character Swap
    (play as an NPC via a “play as” look) and adds an experimental Player model swap section reading
    `GET /api/mymods/char` and staging an `mmChar` `{experimental: true, model}` draft; palette entries added for all
    new tabs.
  - **Auto-revert save recovery** (`v2/src/lib/saveRecovery.ts`, `SaveRecoveryModal.tsx`, `EditView.tsx`): on a failed
    Save edits job, named `save_bad_request` parts, garage refusals (`save_bad_spot`, `save_spot_taken`,
    `save_no_free_spot`, `save_vehicle_limit`, plate/record/shared-car codes, …), inventory-full, Autosave-too-big and
    not-offered cases drop the refused drafts, retry saving the rest and show a Save recovery report listing what was
    reverted, why, and how to fix it; Ctrl+Z restores reverted drafts. `save_bad_spot` was observed in live 2.1 testing.
  - **Version reporting:** `DISPLAY_VERSION` for the v2 UI now uses `vicesave_update.APP_VERSION`, so `/api/state` and
    the startup log show the real UI version (for example `2.2.0-preview.6`) instead of the old `2.0.0` label.
  - **Character Swap UI (`v2/src/components/edit/LookStudioPanel.tsx`, `v2/public/characters/`):** large Lucia / Jason
    selector tab cards with portrait crops from Rockstar's official GTA VI artwork (`SOURCES.md` in that folder; the
    artwork stays Rockstar's, used only as small identification portraits, with letter fallbacks) and current-look /
    staged summaries. Every NPC look card shows a 56 px avatar: official Rockstar artwork crops (Boobie, Brian Heder,
    Cal Hampton, Dre'Quan Priest, Raul Bautista, Roxy and Bae-Luxe), in-game captures from the GTA6.house character
    library (Halifax, Vicki, Lorena, Kodak, Scarlet Sun, Yolanda, Sam Billysgang), GTABites character cards (66 files
    including Andrea, Valentina, Billy, Mia, Camila, Jimmy, Felipe, Donatello, César, Petra, Bret, Kyle,
    Frankie, Tyrone, Shirley, Arnold, Royce, Niko/Hitman, Rob Car Salesman, Hammer Lady and shared Pilot Pete / Pete
    Galecki) and GTA Fandom wiki portraits (Cecilia Richardson, Erin Henshaw, Evelyn Andrews, Rosebud, Yvonne, Jeff,
    Noah, Jalen Wang, Rolo Cristóbal, DWNPLY) — **90 NPC portrait files for 91 looks** via `v2/src/lib/npcPortraits.ts`.
    Looks without a public portrait keep a deterministic gradient initials tile, and the UI is explicit about it: each
    card is chipped **Real portrait** or **Initials tile**, a Portrait filter (All / Real portraits / Initials tiles)
    and a legend show the counts, and the fallback tile has a polished sheen so it never reads as a photo.
    `v2/public/characters/SOURCES.md` lists every source file and the rights note (add `npc/<name>.jpg` plus an
    `NPC_PORTRAITS` entry to light up more).
    `addPieces` only offered for the recipe look that supports it (engine check `charlooks.py` 1487),
    `ownSkin` only when offered; Garage replacement targets restricted to cars standing in a standard garage spot
    (fixes `save_bad_spot`); spot refusal recovery drops one likely garage group per retry and the error boundary
    auto-reloads once on the WebView2 `removeChild`/`#321` startup glitch. Root-cause hardening for that glitch:
    React `#321` is an invalid-hook-call cascade from `removeChild` throwing `NotFoundError`, the signature of an
    external DOM rewrite (page translator / accessibility overlay) moving text nodes behind React's back. `v2/index.html`
    now opts out of translation (`translate="no"`, `notranslate` meta tags) and `v2/src/lib/domGuard.ts` makes
    `removeChild`/`insertBefore` follow a moved node to its real parent instead of throwing (installed in `main.tsx`
    before React mounts); the error boundary auto-reload stays as a last resort.
  - **Completion percentage next to each save (`engine/app.py`, `v2/src/lib/completion.ts`, `SlotCompletionChip.tsx`,
    `SaveList.tsx`, `EditView.tsx`, `CommandPalette.tsx`):** decrypted saves in the engine state carry `completionPct` —
    the game's 100% COMPLETION figure (stored `totalprogressmade/story000`, else the weighted checklist sum, cached by
    file time/size so edits refresh it). The Download / Session / Send back save lists, the Edit "Save to edit" picker
    tiles, the current-save header, Compare save pickers and the quick-jump save entries show a **XX% complete** chip so
    the right save is easy to pick. Saves not decrypted yet show no figure until decrypted.
  - **GarlicSaves queue position & Data Transfer cue (`v2/src/lib/queue.ts`, `SendBackView.tsx`, `App.tsx`,
    `GarlicStatusCard.tsx`, `DownloadView.tsx`, `EditView.tsx`, `SaveList.tsx`):** while a key request, save job or
    background decrypt waits in GarlicSaves' queue, the page shows your live place as it moves up — for example
    “In the GarlicSaves queue — position #196” with ETA when GarlicSaves reports one (rate limits show the retry
    countdown instead; no number is invented when GarlicSaves gives none). It appears in the Send back “Sending” card
    and GarlicSaves status card, the task dock, Download progress, edit decrypt cards and save-list/tile chips. The Send
    back waiting card also shows an unambiguous **WAIT — don’t start Data Transfer on the PS5 yet** cue while preparing
    or in the key gate, then flips to a green **GO NOW — start Data Transfer on the PS5 now** cue at the exact moment
    the engine enters the `waiting_console` stage (with the PS5 menu path); if the PS5 connects early while keys are
    rate-limited, a wait cue says to back out and start again when it turns green.
  - **Lazy-view React #321 fix (`engine/app.py` static serving):** the static handler added `?v=1.63.1` to `index.html`'s
    `src`/`href` for browser cache-busting (needed by the upstream `ui/app.js`), but the v2 page uses content-hashed ES
    module chunks that import `./index-<hash>.js` without the query. The entry loaded a second copy of the whole bundle
    (two React copies), so lazy views (`ConnectView`, `SendBackView`, …) threw React `#321` invalid hook calls or came up
    empty. The rewrite now runs only for the non-v2 page (`not NEXT_UI`), leaving the hashed v2 `index.html` untouched.
  - **Send-back queue wait + "Send it again" retry (`engine/app.py`, `vendor/poc/dt_source.py`, `SendBackView.tsx`):** the
    send-back transfer tool now also hears `DT_ORACLE_WAIT` (up to `KEY_HOLD` = 120 s while queue-wait is on) and passes
    its PS5 socket as `peer`, so a queued GarlicSaves key job can finish and deliver keys to the waiting PS5 instead of
    being aborted at 30 s right before the keys arrive; if the PS5 closes early the wait ends at once. After a cancelled
    or failed send, the Send back card stays visible with a **Send it again** button: disabled with the retry countdown
    while keys are busy/rate-limited, unlocking automatically, then the WAIT → GO NOW cue applies again.
    Every Data Transfer instruction (GO NOW cue, task dock cue, Send back status card, failure steps and help) now says
    to pick ViceSave and **tick only User data, never Console Settings**, so console settings are never transferred.
  - **PS5 NW-102235-3 timeout fix — crowded-queue gate (`engine/app.py`, `v2/src/lib/status.ts`, `SendBackView.tsx`):**
    two live attempts showed the PS5 ending the session at ~5 min 15 s with `NW-102235-3` before requesting any file
    because four key handshakes at ~35 s each on the crowded free queue plus the PS5's own preparation exceeded the
    PS5's ~5-minute Data Transfer limit. The key gate now also waits in `key_gate` while the free queue is crowded
    (`freeQueued > max(60, 3 × workers)`), showing the live counts and the target in the WAIT card, and advances to the
    green GO NOW cue only once the queue is short enough for keys to arrive in a few seconds. Priority accounts are
    not held; the legacy UI carries the `crowded` reason too. A **Try anyway — start the PS5 step now** button on the
    WAIT card (`POST /api/send-anyway`) lets the player skip the crowded-queue wait whenever they prefer to gamble the
    PS5 attempt; the engine logs that it started at the player's request and the 120 s key wait still applies.
  - **Auto-send when unlocked (`v2/src/lib/autoSend.ts`, `SendBackView.tsx`):** a small switch next to the Send button
    ("Auto-send when unlocked") arms an automatic press of Send the moment GarlicSaves keys unlock, so you don't have to
    click again while the button is locked. It makes one attempt per arming, never loops after a failed/cancelled send
    (toggle off and on at the Send-it-again card to re-arm), and stores its state in sessionStorage only. After it
    starts, the WAIT → GO NOW cue and PS5 Data Transfer instructions apply as usual. On the crowded-queue WAIT card,
    an **Auto-try anyway after 2 min** switch waits up to 2 minutes for the queue to clear and then presses Try anyway
    by itself (one attempt per arming, off by default, sessionStorage only).
  - **Preview.4 quick wins (`engine/app.py`, `App.tsx`, `SendBackView.tsx`, `GaragePanel.tsx`, `sendProgress.ts`):**
    packaged builds running from an archive viewer/temp extraction (WinRAR `Rar$EXa…`) report `runFromArchive` and the
    UI shows an "extract the ZIP to a permanent folder" warning card; stale `actionError` banners clear when switching
    steps or after a job finishes cleanly; send-prep shows the engine's real sub-stages (Encrypt with GarlicSaves →
    Import encrypted save → Pack for PS5 transfer) with phase chips above the progress bar; trunkless cars show
    "No trunk" and explain that choosing 2/4/6/10 slots adds a trunk.
  - **GarlicSaves status & best-time card (`v2/src/lib/garlicStatus.ts`, `GarlicStatusCard.tsx`, `SendBackView.tsx`):**
    the Send back step shows a dedicated card for the GarlicSaves account and transfer-key service: plan
    (Priority / free queue), current key-service state with retry timing and recent busy/slow notes, the live public
    queue snapshot (`/api/garlic/stats`: free queue open/closed/cooling down + reopen time, people waiting for keys,
    workers online, total queued, decrypt/encrypt success rates, refreshed every 15 s with a manual refresh), a worker
    share bar, and a plain-language best-time-to-send recommendation (good window, busy window, closed queue, Priority
    lane, or blocked/unreachable key service). The Send back upload and send-prep cards also show status/progress bars
    (indeterminate bar with elapsed time for preparation, determinate file progress bar with percent for the upload).
  - **Trunk cargo contents (`v2/src/lib/trunk.ts`, `GaragePanel.tsx`, `edit.ts`, `EditView.tsx`):** the Trunk editor
    now edits what is stowed in each vehicle's trunk slots and stash bags, not just the trunk size/clear action:
    `GarageTrunkDraft.slots` (a full replacement slot list matching the engine's `trunks` payload) is built with a
    per-car editor using the engine's `trunkCatalog` (`items`, `bags`, `commodities`, `presets`, `qtyMax`), including
    ready-made stash bag presets, bag-filtered loot choices, quantity clamping, clear-all and staged/reviewed diffs.
    Baseline merge and draft sanitising carry trunk slot payloads too.
  - **Police lights & siren editor (`GaragePanel.tsx`, `edit.ts`, `EditView.tsx`):** parked police cars with
    `sirenEdit` get controls for the roof light bar (including bare roof), department livery, light pattern set and
    adding the siren sound part, built from the engine's `sirens` metadata (`options`, `kits`, `departments`) and sent
    as the engine's `garage.sirens` payload (experimental). New `garageSirens` drafts are included in review, counts,
    edit packs, save recovery and applied-baseline carry-over.
  - **Body sliders (`LookStudioPanel.tsx`, `looks.ts`, `types.ts`, `baseline.ts`):** a Body sliders section in Character
    Swap lists the engine's `charLooks.sliders` body controls (layer, options and current `characters[who].shape`),
    stages per-control kit picks (or "Remove control") directly into the character's draft (with or without a look
    swap), sends them as `charLooks[who].shape`, and is handled in review, payload building and baseline carry-over.
  - **Interface languages (`v2/src/lib/i18n.ts`, `v2/public/i18n/*.json`, `SettingsPanel.tsx`, `App.tsx`,
    `EditView.tsx`, `ErrorBoundary.tsx`, `main.tsx`):** a lightweight language layer loads a saved language pack before
    first render and translates the interface chrome — navigation and step labels, Edit tabs, common actions, settings
    headings/close labels, error-boundary actions, theme names and Quick jump/Refresh — into 15 languages
    (Español, Français, Deutsch, Italiano, Português (Brasil), Nederlands, Polski, Русский, Türkçe, Tiếng Việt, 日本語,
    한국어, 简体中文, 繁體中文, العربية with RTL direction), picked under Settings → Language. Longer descriptive text
    stays in English until its translation is added to the language JSON, and unknown keys fall back to English safely.
  - **Garage vehicle thumbnails (`v2/src/components/edit/GaragePanel.tsx`, `v2/src/lib/vehicleImages.ts`,
    `v2/public/vehicles/`):** 229 vehicle renders — 226 GTABites catalog cards matched to model keys and 3 GTA6.house
    renders — shown as 16:9 banners on owned vehicle cards and small row thumbnails in the add / remove / replace
    lists, with an initials tile fallback for the other models (keyed by model key in `VEHICLE_IMAGE_KEYS`, hex
    catalogue ids resolved through `vehicleModelKey`). `v2/public/vehicles/SOURCES.md` lists every source file and the
    rights note.
  - **Upstream Save Garage 1.64.0 port (`engine/` + `v2/`):** ported upstream commits from read-only `origin/main`
    (`81bd9779`) that affect features ViceSave 2.2 exposes; our own React UI wording was written fresh (no upstream UI
    text/support links copied).
    - Engine files taken from upstream where our fork was untouched: `garage.py` (refuse nitrous/KERS boost on
      firetruck/wheelchair as `mod_boost_crash`; `protectionTyresDropped` after an in-game wheel change; skip a garage
      edit on a car the same save removes/replaces instead of `stale_item`), `items.py` (ONE VEST ROW: one vest at
      `slotid_wardrobe_armor_torso`, extra colours left out as `vest_slot`), `vehicleshare.py` (`stock` note + refuse a
      boost on the crash models), `barber.py` + `charlooks.py` (Vicki's own magenta/black two-tone hair at tint 0,
      `reset_shape`/`{'resetShape': true}` and `shapeAny`; hand-built `redneck17b` Redneck Pool (F) look),
      `charlooksnpc.py`/`charlookscache.py`/`npcpiecedata.py` (Nate Bozer, Kordell, Francisco Delgado, Raina Koleva looks),
      `moddedlooks.py`/`garmentfamilies.py`/`garmentnames.py` (SWAT tactical + Vicki outfits, new colours/names),
      `bodysliders.json`, `drafts.py` + `encsave.py` + `platforms.py` (damaged zip errors `platform_bad_zip` /
      `enc_not_image` / `file_partial`). `engine/app.py` was patched manually only for `slot_looks_now` `shape`/`shapeAny`
      and #517 download/account-scoped draft keys (`draft_scope`/`scoped_draft_key`/`draftBase`); `ui/` was not touched.
    - v2 UI: `WardrobePanel.tsx`/`wardrobe.ts` warn before adding extra Hair, Make-up or Tattoos (per character per
      session; single picks and the Appearance bulk add), and bulk `categoryIds` skip the body armour vest slot
      `9fd13851` while single-vest picks stay available; `GaragePanel.tsx` shows the dropped tyre-armour note, disables
      nitrous for the crash models in the upgrade picker and boost options in the mod shop, and surfaces the engine
      refusal message; `LookStudioPanel.tsx`/`looks.ts`/`edit.ts`/`EditView.tsx`/`types.ts` add **Reset to default**
      (staged as `{resetShape: true}` alone, sliders disabled while staged, review shows “Reset to default”);
      `BlueprintsPanel.tsx`/`blueprints.ts` show “This code is for: <model>” and explain the stock-build and
      skipped-parts notes; `errors.ts`/`status.ts`/`saveRecovery.ts` add clearer item-limit wording (“ViceSave's safe
      item limit, not the free slots the game shows”), `mod_boost_crash` and damaged-zip messages. Tests:
      `v2/tests/upstreamPort.test.ts` plus updated `saveRecovery.test.ts` (183 passing); selected upstream engine tests
      (nitro, tyres, vest, stale, reset, Vicki, redneck, NPC adds, share model/stock, drafts scope, modded looks,
      shapesync) passed against the ported engine (162 passed / 19 skipped in the focused run; 207 passed in the
      follow-up run, only the unported outfit-share feature test failing as expected).
    - Second add-on pass from upstream 1.64.0: `charlooks.py` now has the off-by-default first-zone redraw
      (`REDRAW_ZONE1`, `redraw: true` flag, holes-only, reversible; presets expose `redraw: true` for Vicki);
      `engine/givetools.py`, `savedit.py` (`giveTools` step) and `app.py` (`slot_items` `giveTools`, `patch_edits`
      `giveTools`) write the Snap Gun / Key Cloner early (item row, award, unlock state, `acquired` stat and
      `uniqueequipmentacquired`). v2: Character Swap shows the **Redraw the hair colour and body (experimental)** tick
      for looks that offer it and stages `charLooks[who].redraw`; Wardrobe has a **Give tools early** section staging
      `giveTools` picks, wired into payloads, review, counts, recovery (`tools_layout`), baseline carry-over and edit
      packs; errors/status explain `tools_layout`. Upstream `test_vickiredraw2_164.py` and `test_givetools.py` pass
      against the ported engine (41 passed / 13 skipped in the focused run, skips are save-file-dependent). Tests:
      `v2/tests/upstreamAdds.test.ts` (187 passing).
  - **Send-back tuning after live NW-102235-3 failures (`engine/app.py`, `engine/garlicstats.py`, `vendor/poc/dt_source.py`, `v2/src/components/SendBackView.tsx`, `v2/src/lib/status.ts`):** live attempts showed the PS5 needs four sequential key handshakes (command + data, twice) and spends 80–150 s of its own preparation between the two sessions, all inside a ~5–6 minute Data Transfer window; at 185 waiting / ~20 free-job workers the handshakes took 32–95 s each (and one POST was rejected with HTTP 429), so the old `max(60, 3 × workers)` gate let attempts start too early. Now `key_queue_crowded` estimates each handshake as `1.0 s + 2.5 s × freeQueued / min(workers_online, free_running)` (new `freeRunning` from `/api/garlic/stats`) and holds the PS5 step until all four handshakes fit in ~40 s (about 3.6× free-running workers: ~97 waiting at 27 running, ~144 at 40), also requiring the median of our last four real GarlicSaves handshakes within 30 minutes to meet the same budget (ignored when the queue is nearly empty). Successive live calibration: `4 s + 10 s` / 70 s predicted 23.5 s at 87 waiting / 40 running when actual keys were 1.7–1.8 s (success, 17/17 files on 2026-12-19); `1.5 s + 3 s` / 40 s still flagged 85 waiting / 27 running at 10.9 s when actual keys were 1.5–1.7 s (success, 11/11 files); the current model passes both while still holding 185 waiting / 20 running where keys took 32–95 s; `KEY_GATE_PROBE` refreshes stats every 15 s. `DT_ORACLE_WAIT` for send-back rose from 120 s to 300 s (still aborts at once when the PS5 closes via `peer=sock`). If a handshake times out and the PS5 does not reconnect within 60 s, the upload ends with `send_keys_late` instead of sitting in `console_connected` until the 15-minute stall limit. The WAIT card/status explain the estimated per-key time and budget, the **Try anyway** button now asks for confirmation with the risk explained, and the helper text no longer suggests cancelling and retrying on a busy queue. After the next live attempt ended at 303 s with the fourth key arriving 1 s after the PS5 closed, the measured PS5 cutoff (~5 minutes from Data Transfer start, not 8) replaced `PS5_KEY_MINUTES` (engine and legacy UI), and held `ppr_derive` status checks stay at 1 s for the first 60 s (was 30 s, then every 3 s) so ready keys are picked up without extra delay. v2 tests 188 passing; `tests/test_garlicstats_159.py` and `tests/test_sendkeys_160.py` pass.
  - **Preview.2 polish:** `SmartStatus` is imported directly (no tiny lazy Suspense boundary on the Session dashboard),
    the error boundary remounts a fresh app tree on retry and puts “Reload window” first, recovery report entries link
    straight to the tab to fix, the Edit tab row scrolls horizontally instead of wrapping, and a Save Doctor health
    badge (score + items to review) sits in the Edit workspace header. UI version label is `2.2.0-preview.6`.
- **Test adjustments:** the sign-in/revoke tests that assert the device name, the progress-export app name, and
  `tests/test_garlicstats_159.py` remains at its original count (`Stats.get(force=...)` keeps the exact
  `GARLIC_STATS.get()` occurrences unchanged).

## What is unchanged

- The upstream save-editing engine, GarlicSaves client, PS5 Data Transfer code, updater and upstream protocol behaviour
  remain the upstream implementation except for ViceSave's additive changes recorded above in this file: branding
  strings, the local diagnostics log hooks, hub/history routes, the local-edit POST allow-list entries, the own relay
  module/settings, the status vocabulary and fork tests. No upstream protocol or save format was reimplemented or
  removed.
- The upstream `NOTICE` terms, `LICENSE`, `CREDITS.md` and attribution to Save Garage by NotHGM are kept.

## Name and marks

"ViceSave" and "CoronaSend" are the names of this modified version and its maker. It uses its own name, wordmark
and icon, as the upstream additional terms require of modified versions. "Save Garage" and "NotHGM" remain the
marks of the original project. "GTA", "Grand Theft Auto" and "PlayStation" are trademarks of their respective owners.
