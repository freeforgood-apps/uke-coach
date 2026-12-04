# How to update Uke Coach

This repo (freeforgood-apps/uke-coach) is the source. `index.html` is the whole app. `rebuild.py` (in this repo) refreshes the privacy lock and sets the version.

## Steps for any change
1. Get the current files from this repo.
2. Edit `index.html`. Keep the app in one file.
3. Run `python3 rebuild.py <new version>` in the repo folder (or `python3 rebuild.py` to refresh the lock only). It refreshes the privacy lock and sets the version in `index.html` and `sw.js`. `python3 rebuild.py --check` changes nothing and says if the lock or the versions are out of date.
4. Test it in a headless browser: every tab and the About screen, light and dark, phone, small phone with extra large text, iPad and desktop sizes, offline, and old or damaged saved settings. Test the tuner with a stand-in mic: start Chrome with `--use-fake-ui-for-media-stream --use-fake-device-for-media-stream --use-file-for-fake-audio-capture=<a WAV of plucked strings>`, one WAV per case (in tune, a bit low, too high, low G, far off). Then run the toolkit's accessibility checker on every screen (set the toolkit up first, see its README, and serve this folder on port 8770):
   ```
   node /tmp/toolkit/a11y-check.mjs http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#tab-chords' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#tab-chords' --click 'details.help>summary' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#tab-chords' --click '#leftHand' --click '.chip[data-chord=Bb]' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#tab-strum' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#tab-learn' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#aboutBtn' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#installHow' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#listenBtn' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click '#lowG' http://127.0.0.1:8770/index.html
   node /tmp/toolkit/a11y-check.mjs --click 'input[name=tuneStr][value="0"]' http://127.0.0.1:8770/index.html
   ```
   Add a line for every new sheet or screen. A `matched nothing` error means the taps changed, so fix the list. The checker has no mic, so also run axe on Tune while listening (in tune, a bit low, the low G hint) and with the mic blocked, using the stand-in mic above.
5. Save the changed files to this repo, plus a new CHANGELOG.md entry, an update to PROGRESS.md, and README.md (a new headless Chrome row at the top of **Tested on**, and any feature or wording change). All files sit flat at the top of the repo, except the tag workflow. They can also be uploaded by hand from a phone.
6. The "Tag new versions" workflow adds the `vX.Y.Z` tag when a new version reaches main. Check its run passed.
7. Open the live site on a real iPhone and do the Done when check in PROGRESS.md.

From the first release (stage 6), the self-test and the toolkit's `release-check.sh` join these steps, `rebuild.py` builds `selftest.html` too, and About gets its self-test link.

## Things that must not break
- **The privacy lock.** `index.html` carries a Content-Security-Policy that only lets scripts run whose exact sha256 fingerprint is listed, and blocks every outside request (`connect-src 'none'`). Any edit to a script changes its fingerprint. Always run `rebuild.py` after editing, or the app won't start. The lock also blocks the page's own `fetch()`, so the app never fetches anything; sounds are made in code (Web Audio).
- **Names that never change, or people lose their settings.** Everything the app saves is one JSON object under the localStorage key `uke-coach-v1`, with `"v": 1`. So far it holds `textSize` (1 normal, 2 large, 3 extra large), `installDone` (the Home Screen card was dismissed), `hand` (`"right"` or `"left"`) and `tuning` (`"standard"` or `"lowG"`). Later stages add `tempo` and `done` (see PROGRESS.md). Each field is checked when it's read; a bad or missing one falls back to its default, and damaged JSON means defaults. Fields this version doesn't know (from a newer one) are kept when it saves, and `__proto__`, `constructor` and `prototype` are never copied.
- **The offline cache name** must start with `uke-coach-`. The site shares freeforgood-apps.github.io with Till Payday, Study Coach and other apps, and `sw.js` only clears its own caches. Nothing in the app may ever clear storage it doesn't own (no `localStorage.clear()`, no deleting every cache).
- **The offline copy is only the app.** `sw.js` saves a page for offline use only when it's the app itself (`./` or `index.html`), so opening another page here (like the self-test, later) can't replace it.
- **No outside requests.** Fonts are built in (Atkinson Hyperlegible, Bricolage Grotesque, DM Mono, all SIL Open Font License), the same as Till Payday's. Don't add Google Fonts, a CDN or audio files. The lock would block them anyway.
- **APP_VERSION** in the app and the version in `sw.js` must match. `rebuild.py` sets both. The tagging workflow (`.github/workflows/tag-new-versions.yml`, a copy of Best Guess's) reads it to add the version tag, so keep it written as `APP_VERSION = "X.Y.Z"`.
- **Anything from saved data or typing goes on screen as text only,** through the toolkit's `el()` (or `svgEl()`, its twin for the chord diagrams) or `textContent`, never `innerHTML`.
- **Chords are data.** Each chord in `CHORDS` lists frets and fingers from the top string to the bottom (G, C, E, A), with 0 for open. If you add or change one, check its fingers against a published chord chart, and check that its notes are the chord's notes (stage 2's tests did this for every chord; stage 6's self-test keeps it). Left-handed mode only mirrors the drawing: the steps still name G, C, E and A, and a strum still starts on the G string.
- **Sound is made in code** with Web Audio (`OPEN_NOTES` is standard tuning as MIDI notes, `LOW_G_NOTES` low-G tuning, and `openNotes(S.tuning)` picks one, for the tuner's notes and the chords alike). It starts only on a tap, and `silence()` stops it when you leave a tab, pick another chord, play another note or hide the app. Before playing it sets `navigator.audioSession.type = "playback"`, so iPhones (iOS 17 and later) play it even in silent mode; music in another app may pause.
- **The mic is only for the tuner, and only while listening.** `startListening()` asks for it only when Listen is tapped, never on load. It's never connected to the speaker, and nothing from it is saved or sent. `stopListening()` turns it off and closes its audio on Stop, on leaving the Tune tab (`showView`), when the app is hidden, when a note plays, when the mic is taken away and after a quiet minute. Keep every one of those. Before asking, it sets `navigator.audioSession.type = "play-and-record"`, and `"auto"` after.
- **The tuner math is plain functions** (`detectPitch`, `centsOff`, `matchString`, `tuneLevel`): numbers in, numbers out, with no screen code, so they can be tested alone. In tune is within 5 cents. The words for low always say tighten, and for high, loosen.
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
