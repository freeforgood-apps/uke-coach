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

## The plan

Bottom tabs: **Tune · Chords · Strum · Learn**, plus an About screen.

- **Tune:** mic tuner that says in words "a bit low", "a bit high" or "in tune", with a needle. Plays each string's note. Standard GCEA, with a low-G option.
- **Chords:** finger diagrams for the common chords, finger numbers, a text version for screen readers, strum or pluck to hear it, and a left-handed flip.
- **Strum:** patterns (all down strums, the island strum and more), a metronome with tempo, a relaxed mode, and the chord-change drill.
- **Learn:** about 8 short lessons, from holding the uke to a first song. Listen and large text, like Study Coach.
- **About:** version, official link, privacy promise, self-test link, "a one-person volunteer project, built with help from AI", "not a replacement for a real teacher", and the feedback address.

What it saves, under `uke-coach-v1`:

```json
{ "v": 1, "hand": "right", "tuning": "standard", "tempo": 80, "textSize": 1, "done": [] }
```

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

## Where things stand

- Repo made and plan saved. No app code yet. Pages isn't turned on yet (end of stage 1).
- The repo is on the monthly app security sweep's list (added Dec 3, 2026).

## Next up: stage 1, the shell

Done when (the owner's quick iPhone check once it's live):

- Added to the Home Screen, it opens full screen with its own icon.
- With Wi-Fi and data off, it still opens, in light and dark mode.
