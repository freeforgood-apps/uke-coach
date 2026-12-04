# Uke Coach: progress

## Brief

- **What it is:** a free ukulele coach for anyone learning: a tuner, a chord finder, strumming with a metronome, and beginner lessons. One installable web app that works offline. No ads, no accounts, nothing sent anywhere.
- **Who it's for:** anyone picking up a ukulele, including total beginners, kids, left-handed players, people in noisy rooms, people who are hard of hearing, and screen reader users.
- **Project type:** 2, a web tool (app-builder Part 4). It saves only settings and which lessons are done, under one key. No backup system.
- **Ground rules:** free, with no ads, accounts or tracking. Collects nothing, since kids may use it. The owner stays anonymous. Plain, warm words. Mic sound never leaves the phone.
- **Where things live:** this repo, flat files in Till Payday's layout. Live at https://freeforgood-apps.github.io/uke-coach/ once Pages is on. Feedback: freeforgood-apps+uke@proton.me.

## Names (decided once, never renamed)

| What | Name |
|---|---|
| App name | Uke Coach |
| Repo and web folder | `uke-coach` |
| Storage key | `uke-coach-v1` |
| Cache prefix | `uke-coach-` |
| Backup code prefix | none (type 2, no backups) |

## Decisions

- **Name:** checked Dec 2026. No app called Uke Coach turned up; the closest is Roadie Coach, which is different enough.
- **Copies:** website only for now. An Android build may come later, if the owner asks. No Claude copy (retired for all apps, Nov 2026).
- **Sounds are made in code** (Web Audio), so there are no audio files and no outside requests.
- **The tuner also plays each string's note,** so it's useful without the mic.
- **The mic is asked for only when someone taps Listen,** with a plain reason, and turned off when they leave the Tune tab or the app is hidden.
- **Songs only from before 1929** (public domain). Never modern lyrics.
- **Extras in v1:** left-handed mode (with Chords), low-G tuning (with the Tuner), and a chord-change drill (with Strum).
- **The metronome's beat light is gentle,** never flashing, and respects Reduce Motion. There's a relaxed, slower mode.
- **SHA-1 repo:** SHA-256 is still a GitHub preview and may not work with Pages or Actions.
- **About is a screen, not a fifth tab.** An About button at the top opens it; Back or Esc closes it. It also holds text size and the Home Screen steps, since there's no settings tab. Tabs use `aria-current="page"` (not ARIA tabs), so no tab is marked while About shows.
- **Text size is saved as 1, 2 or 3** (normal, large, extra large), not a scale number.
- **Saving keeps fields it doesn't know,** so an older open copy can't wipe a newer version's settings. `__proto__`, `constructor` and `prototype` are never copied.
- **Look:** koa brown and warm gold, so it's told apart from Till Payday's teal and Ownsight's terracotta. The icon is a dark brown ukulele on gold. Same built-in fonts as Till Payday and Ownsight.
- **CodeQL's "Bad HTML filtering regexp" on `rebuild.py` is a false positive** (dismissed Dec 3, 2026, in this repo and Ownsight's). The `<script>` pattern only finds the app's own inline scripts to fingerprint them for the privacy lock; no outside HTML goes through it, and the toolkit's `lock.py` uses the same one. CodeQL opens a new alert when that line moves, so dismiss it the same way ("False positive", with that reason).
- **`el()` comes in with stage 2,** the first time data goes on screen. The self-test link in About comes with stage 6.

## The plan

Bottom tabs: **Tune · Chords · Strum · Learn**, plus an About screen.

- **Tune:** mic tuner that says in words "a bit low", "a bit high" or "in tune", with a needle. Plays each string's note. Standard GCEA, with a low-G option.
- **Chords:** finger diagrams for the common chords, finger numbers, a text version for screen readers, strum or pluck to hear it, and a left-handed flip.
- **Strum:** patterns (all down strums, the island strum and more), a metronome with tempo, a relaxed mode, and the chord-change drill.
- **Learn:** about 8 short lessons, from holding the uke to a first song. Listen and large text, like Study Coach.
- **About:** version, official link, privacy promise, self-test link, "a one-person volunteer project, built with help from AI", "not a replacement for a real teacher", and the feedback address.

What it saves, under `uke-coach-v1`:

```json
{ "v": 1, "hand": "right", "tuning": "standard", "tempo": 80, "textSize": 1, "installDone": false, "done": [] }
```

So far (stage 1) only `textSize` and `installDone` are used. Each stage adds its own fields, each checked when read.

### Security plan review

- **Worth protecting:** mic privacy, people who use it (maybe kids), the owner's anonymity, and the other apps' data on the shared address.
- **Build in:** the privacy lock (`default-src 'none'`, `connect-src 'none'`), the referrer tag, `el()`, prefixed storage and cache names, never clearing all storage or caches, `SECURITY.md`, `.gitignore`, and the pinned Actions header for the tag workflow.
- **Avoid:** outside audio, fonts or CDNs; analytics; modern song lyrics.

### Re-check while building (iPhone)

- The mic inside a Home Screen app.
- Silent mode muting Web Audio (look at `navigator.audioSession`).
- Sound volume while the mic is on.

## Stages (one chat each)

1. **Shell:** installable, offline, both themes, safe areas, version shown, privacy lock on, the four tabs with placeholder screens, and About.
2. **Chords,** with left-handed mode.
3. **Tuner,** with low-G.
4. **Strum,** with the metronome and the chord-change drill.
5. **Lessons.**
6. **Self-test and first release** (app-test-release Part 9).

## Where things stand (Dec 3, 2026)

- **0.1.1 (stage 1, the shell) is live** at https://freeforgood-apps.github.io/uke-coach/ (Pages on, from main, / (root); HTTPS enforced). Not shared yet. It installs, works offline, follows light and dark, keeps clear of the notch and Home bar (safe areas), shows its version on the About screen, and has the privacy lock on. Four bottom tabs say what's coming; About has text size, Home Screen steps and the About card.
- **Tested** (CHANGELOG.md has the details): 194 headless Chrome checks passed (0.1.1), 4 of 4 planted bugs were caught, the accessibility checker was clean on all 4 tabs and About at 4 sizes in light and dark, and contrast was computed for 52 color pairs (all pass).
- **Checked on the owner's iPhone** (Dec 3, 2026, live site, 0.1.1): added to the Home Screen, it opens full screen with its own icon, and it opens offline in light and dark mode. Stage 1's Done when lines passed and are retired (both need a real phone, so they don't become tests).
- **Not tested yet:** VoiceOver on a real iPhone, and the Android Install button (headless Chrome never offers one).
- **Tags:** `v0.1.0` and `v0.1.1` are on GitHub (added by the "Tag new versions" workflow; both runs passed).
- **GitHub settings** match Ownsight's (checked Dec 3, 2026): Advanced Security from the org (private vulnerability reporting, Dependabot alerts and security updates, CodeQL default setup, secret scanning with push protection), Actions (pinned SHAs, read-only token) and General.
- The repo is on the monthly app security sweep's list (added Dec 3, 2026).

## Next up

- **Stage 2: Chords,** with left-handed mode. Draft its Done when lines first. Bring in the toolkit's `el()` for anything built from data, and add `hand` to the saved settings.
