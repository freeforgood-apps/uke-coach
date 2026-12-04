# How to update Uke Coach

This repo (freeforgood-apps/uke-coach) is the source. `index.html` is the whole app. `rebuild.py` (in this repo) refreshes the privacy lock, sets the version and builds `selftest.html` from `index.html`.

## Steps for any change
1. Get the current files from this repo.
2. Edit `index.html`. Keep the app in one file.
3. Run `python3 rebuild.py <new version>` in the repo folder (or `python3 rebuild.py` without a version). It refreshes the privacy lock, sets the version in `index.html`, `sw.js` and the self-test, and builds `selftest.html` from `index.html`. `python3 rebuild.py --check` changes nothing and says if the lock, the self-test or the versions are out of date. Never edit the app part of `selftest.html` by hand: it's rebuilt every time. The self-test's own code (the runner) is the last script in `selftest.html`; edit it there, then run `rebuild.py`.
4. Test it in a headless browser: every tab and the About screen, light and dark, phone, small phone with extra large text, iPad and desktop sizes, offline, and old or damaged saved settings. Test with Reduce Motion both on and off (Playwright's `reducedMotion`), and check what plays by watching the oscillators the page starts. Then run the toolkit's release check, which runs the self-test at 3 sizes, checks the versions and the lock, and runs the accessibility checker on the app, the self-test page and each screen one tap away (set the toolkit up first, see its README):
   ```
   bash /tmp/toolkit/release-check.sh . selftest.html --click 'details.help>summary' --click '#tab-strum' --click '#tab-learn' --click '#aboutBtn' --click '#installHow'
   ```
   Then serve this folder on port 8770 and run the accessibility checker on the screens that need more than one tap (the first lines repeat the release check's, for a change that only needs the checker):
   ```
   node /tmp/toolkit/a11y-check.mjs http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click 'details.help>summary' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#leftHand' --click '.chip[data-chord=Bb]' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#tab-strum' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#tab-strum' --click '#drill' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#tab-strum' --click '#stepMode' --click '#playBtn' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#tab-learn' http://127.0.0.1:8770/index.html
   for l in meet hold press strum c-am f-g change song; do node /tmp/toolkit/a11y-check.mjs --click '#tab-learn' --click "button[data-lesson=$l]" http://127.0.0.1:8770/index.html; done
   node /tmp/toolkit/a11y-check.mjs --click '#aboutBtn' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#installHow' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#aboutBtn' --click '#moveBring' http://127.0.0.1:8770/index.html
   ```
   Add a line for every new sheet or screen. A `matched nothing` error means the taps changed, so fix the list. The checker can't wait for sound, so also run axe yourself on Strum while playing the drill, the song while playing along, the move code's confirm step and an error, a lesson with Reduce Motion on, and the self-test's report (run it first) at 3 sizes in light and dark. Run the self-test once more with Reduce Motion on, and after a change to the runner, plant a few bugs in a scratch copy of `index.html` to see them caught.
5. Save the changed files to this repo, plus a new CHANGELOG.md entry, an update to PROGRESS.md, and README.md (a new headless Chrome row at the top of **Tested on**, and any feature or wording change). All files sit flat at the top of the repo, except the tag workflow. They can also be uploaded by hand from a phone.
6. The "Tag new versions" workflow adds the `vX.Y.Z` tag when a new version reaches main. Check its run passed.
7. Open the live site on a real iPhone, do the Done when check in PROGRESS.md, and run the self-test there (About → Run the self-test). Record the result in CHANGELOG.md, PROGRESS.md and README.md's **Tested on** table.

## Things that must not break
- **The privacy lock.** `index.html` carries a Content-Security-Policy that only lets scripts run whose exact sha256 fingerprint is listed, and blocks every outside request (`connect-src 'none'`). Any edit to a script changes its fingerprint. Always run `rebuild.py` after editing, or the app won't start. The lock also blocks the page's own `fetch()`, so the app never fetches anything; sounds are made in code (Web Audio).
- **Names that never change, or people lose their settings.** Everything the app saves is one JSON object under the localStorage key `uke-coach-v1`, with `"v": 1`. It holds `textSize` (1 normal, 2 large, 3 extra large), `installDone` (the Home Screen card was dismissed), `hand` (`"right"` or `"left"`), `tempo` (a whole number from 40 to 160) and `done` (the names of the lessons ticked off, in lesson order). A `tuning` field from 0.3.0 isn't read any more but is kept. Lesson names (`meet`, `hold`, `press`, `strum`, `c-am`, `f-g`, `change`, `song`) never change, or people lose their ticks. Ticks for lesson names this version doesn't know (from a newer version) are kept after its own when it saves (`otherDone()`: short lesson-style names only, once each, at most 100). They're never shown or counted, and the self-test checks they survive. Each field is checked when it's read; a bad or missing one falls back to its default, and damaged JSON means defaults. Fields this version doesn't know (from a newer one) are kept when it saves, and `__proto__`, `constructor` and `prototype` are never copied.
- **The offline cache name** must start with `uke-coach-`. The site shares freeforgood-apps.github.io with Till Payday, Study Coach and other apps, and `sw.js` only clears its own caches. Nothing in the app may ever clear storage it doesn't own (no `localStorage.clear()`, no deleting every cache).
- **The offline copy is only the app.** `sw.js` saves a page for offline use only when it's the app itself (`./` or `index.html`), so opening another page here (like the self-test) can't replace it.
- **The self-test never touches real settings.** `rebuild.py` makes `selftest.html` from `index.html` by swapping the line `const KEY = "uke-coach-v1";` for `"uke-coach-selftest-v1"` (so keep that line exactly as it is) and giving it its own title, then adds the runner last. Everything the self-test saves goes under `uke-coach-selftest-v1`, plus a session note (`uke-coach-selftest-v1-run`) saying where a run is up to, since it reloads the page to test saved settings. Before anything else, the runner checks with one text size tap that the app on its page saves under that name. If not, it stops, and if that tap reached the real settings it puts them back exactly as they were. It ends by deleting what it saved and checking the real `uke-coach-v1` settings are unchanged.
- **The self-test is silent.** It stands in for Web Audio (writing down every note's pitch, start, stop and loudness instead of playing it, on a clock it can speed up), the iPhone audio session, read aloud and the clipboard. If the app starts using a Web Audio call the stand-in doesn't know, add it to the stand-in, or the self-test fails. It also stands in for Reduce Motion while it checks both ways.
- **The self-test's standard hooks** stay as they are, so the toolkit's runner works: **Run self-test** is `#st-go`, and the report box `#st-sum` starts with PASSED or FAILED.
- **No outside requests.** Fonts are built in (Atkinson Hyperlegible, Bricolage Grotesque, DM Mono, all SIL Open Font License), the same as Till Payday's. Don't add Google Fonts, a CDN or audio files. The lock would block them anyway.
- **APP_VERSION** in the app, the version in `sw.js` and the self-test's must match. `rebuild.py` sets them all. The tagging workflow (`.github/workflows/tag-new-versions.yml`, a copy of Best Guess's) reads it to add the version tag, so keep it written as `APP_VERSION = "X.Y.Z"`.
- **Anything from saved data or typing goes on screen as text only,** through the toolkit's `el()` (or `svgEl()`, its twin for the chord diagrams) or `textContent`, never `innerHTML`.
- **Chords are data.** Each chord in `CHORDS` lists frets and fingers from the top string to the bottom (G, C, E, A), with 0 for open. If you add or change one, check its fingers against a published chord chart, and check that its notes are the chord's notes. The self-test checks every chord against its own copy of the chord chart and music theory, so add a new chord there too (`CHART` in the runner). Left-handed mode only mirrors the drawing: the steps still name G, C, E and A, and a strum still starts on the G string.
- **Sound is made in code** with Web Audio (`OPEN_NOTES` is standard tuning as MIDI notes). It starts only on a tap. `silence()` stops what's ringing, and `stopPlayer()` stops the beat and anything planned ahead. Both run when you leave a tab or hide the app, and `stopSpeak()` stops Listen at the same time. Before playing it sets `navigator.audioSession.type = "playback"`, so iPhones (iOS 17 and later) play it even in silent mode; music in another app may pause.
- **Motion is gentle and never flashes.** Anything that moves by itself goes through `motion()` (which does nothing with Reduce Motion on) or a CSS animation inside a `.loop` (which the Reduce Motion rule stops unless that loop's Play was tapped). Every loop keeps its Pause button, and every picture has the same thing in words next to it.
- **The beat is planned ahead** on the Web Audio clock (`planAhead()`, 0.12 seconds), and the screen follows what's heard (`drawPlayer()`). Don't time sounds with `setTimeout`.
- **The move code** is checked with the toolkit's `parseBackup()`, then rebuilt from known fields only, and it replaces nothing until the second tap. Keep all three.
- **The tab bar is fixed at the bottom.** Page content keeps enough space below it (`.wrap`'s bottom padding and `scroll-padding-bottom`, both from `--bar-h`), so nothing hides behind the bar. If the bar gets taller, raise `--bar-h`.
- **About is a screen, not a tab.** The header's About button opens it, Back or Esc closes it, and focus goes back to the button that opened it. While it shows, no tab is marked current.
- **Colors are variables** with light and dark values, plus stronger ones for "Increase contrast". After changing one, recompute its contrast in code: 4.5:1 for text, 3:1 for large text, icons and borders that matter.
- **Spoken names match the screen.** A button with an aria-label must include the words on it (WCAG 2.5.3), and every text box needs a label you can see.
- **The icons** are the header's ukulele drawing, dark brown (#3F2407) on gold (#E9A93E), rendered at each size. The maskable one keeps the ukulele inside the middle 80% circle.

## Phone steps
- **Turn on the website** (once): repo **Settings** → **Pages** → under **Build and deployment**, set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**. Then check **Enforce HTTPS**.
- **Upload files by hand:** repo → **Add file** → **Upload files**.
- **Install it:** open the link in Safari → **Share** → **Add to Home Screen**.

What changed in each version, and how it was tested, is in CHANGELOG.md.
