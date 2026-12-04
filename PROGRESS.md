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
| Move code prefix | `UKECOACH1:` (the move-to-another-device code, from stage 5; no backup system) |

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
- **`el()` came in with stage 2** (the chord buttons and steps), with `svgEl()`, its twin for the diagram drawing. The self-test link in About comes with stage 6.
- **Chords in v1:** the 13 common ones (owner's pick, Dec 3, 2026): C, Am, F and G under "Start with these", then G7, C7, A7, D, Dm, Em, A, E7 and B♭. D7 is left out for now: charts show different shapes for it, most with a barre. Add it with lessons if a song needs it.
- **Fingerings were checked** against a published chord chart (muted.io, Dec 2026). The tests also read each diagram back and check its four notes are exactly the chord's notes.
- **Tapping a chord only shows it** (owner's pick): Strum and Pluck play it, so browsing in public stays quiet.
- **Sound plays even in silent mode** (Claude's recommendation when the owner asked, Dec 3, 2026): before playing, the app sets `navigator.audioSession.type = "playback"` (iOS 17 and later). A tap always makes sound, like music apps; music in another app may pause. On older iPhones the switch still decides, and a hint under the buttons says so. One line to change if it's annoying.
- **Notes are oscillators with a plucked-string tone,** not sound files or a Karplus-Strong buffer, so every note is exactly in tune. The tuner's play-a-note (stage 3) reuses `playNote()`.
- **Left-handed mirrors the drawing only:** the A string goes on the left, but the steps still name G, C, E and A, and a strum still starts on the G string (it's still the top string in playing position).
- **Moving between devices** (owner's idea, Dec 3, 2026): a "move to another device" code. Copy it on one device, paste it on the other (Safari to the Home Screen app too). Nothing is sent anywhere. No automatic sync: that would need accounts and a server, which breaks the promise. It comes with Lessons (stage 5), when there's progress to carry: checked with the toolkit's `parseBackup()`, with a two-tap confirm before it replaces anything. It's a small move code, not Part 6's backup system (no reminders or automatic copies).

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

So far (stage 2) `textSize`, `installDone` and `hand` are used. Each stage adds its own fields, each checked when read.

### Security plan review

- **Worth protecting:** mic privacy, people who use it (maybe kids), the owner's anonymity, and the other apps' data on the shared address.
- **Build in:** the privacy lock (`default-src 'none'`, `connect-src 'none'`), the referrer tag, `el()`, prefixed storage and cache names, never clearing all storage or caches, `SECURITY.md`, `.gitignore`, and the pinned Actions header for the tag workflow.
- **Avoid:** outside audio, fonts or CDNs; analytics; modern song lyrics.

### Re-check while building (iPhone)

- The mic inside a Home Screen app.
- Silent mode: Chords now sets `navigator.audioSession.type = "playback"`. Check that Strum plays with silent mode on.
- Sound volume while the mic is on.

## Stages (one chat each)

1. **Shell:** installable, offline, both themes, safe areas, version shown, privacy lock on, the four tabs with placeholder screens, and About.
2. **Chords,** with left-handed mode.
3. **Tuner,** with low-G.
4. **Strum,** with the metronome and the chord-change drill.
5. **Lessons,** plus the move-to-another-device code.
6. **Self-test and first release** (app-test-release Part 9).

## Where things stand (Dec 3, 2026)

- **0.2.0 (stage 2, Chords)** is on GitHub; the live site updates within a minute or two. 13 chords with finger diagrams, plain-words steps, Strum and Pluck, a Left-handed switch saved as `hand`, and "How to read a chord diagram". Not shared yet.
- **Tested** (CHANGELOG.md has the details): 761 headless Chrome checks passed, 6 of 6 planted bugs were caught, the accessibility checker was clean on all 4 tabs, About, Chords with the help open and Chords left-handed, at 4 sizes in light and dark, and contrast was computed for 40 new color pairs (all 5.1:1 or more). The stage 2 checks live outside the repo for now; the chord checks (notes, fingers against the chart, pitch) go into the self-test at stage 6.
- **0.1.1 (stage 1)** passed the owner's iPhone check (Dec 3, 2026): Home Screen, full screen, own icon, offline in light and dark.
- **Not tested yet:** 0.2.0 on a real iPhone (sound, silent mode, the Done when lines below), VoiceOver on a real iPhone, and the Android Install button (headless Chrome never offers one).
- **Tags:** `v0.1.0`, `v0.1.1` and `v0.2.0` are on GitHub (added by the "Tag new versions" workflow; every run passed).
- **GitHub settings** match Ownsight's (checked Dec 3, 2026): Advanced Security from the org (private vulnerability reporting, Dependabot alerts and security updates, CodeQL default setup, secret scanning with push protection), Actions (pinned SHAs, read-only token) and General.
- The repo is on the monthly app security sweep's list (added Dec 3, 2026).

## Next up

- **The owner's iPhone check of stage 2** on the live site. Done when:
  1. On the Chords tab I can tap any chord, see a clear finger diagram with finger numbers, and hear it strummed or plucked.
  2. Turning on Left-handed flips every diagram, and it stays flipped after I close and reopen the app.
  Also try Strum with silent mode on.
- **Stage 3: Tuner,** with low-G. Draft its Done when lines first. Reuse `playNote()` for each string's note, and add `tuning` to the saved settings.
