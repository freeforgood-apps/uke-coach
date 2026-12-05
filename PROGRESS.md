# Uke Coach: progress

## Brief

- **What it is:** a free ukulele coach for anyone learning: a chord finder, strumming with a beat and 7 techniques, and beginner lessons up to a first song, with moving pictures drawn in code. One installable web app that works offline. No ads, no accounts, nothing sent anywhere.
- **Who it's for:** anyone picking up a ukulele, including total beginners, kids, left-handed players, people who are hard of hearing, and screen reader users.
- **Project type:** 2, a web tool (app-builder Part 4). It saves only settings and which lessons are done, under one key. No backup system; a small move code carries them to another device.
- **Ground rules:** free, with no ads, accounts or tracking. Collects nothing, since kids may use it. The owner stays anonymous. Plain, warm words. Motion stays gentle and never flashes.
- **Where things live:** this repo, flat files in Till Payday's layout. Live at https://freeforgood-apps.github.io/uke-coach/. Feedback: freeforgood-apps+uke@proton.me.

## Names (decided once, never renamed)

| What | Name |
|---|---|
| App name | Uke Coach |
| Repo and web folder | `uke-coach` |
| Storage key | `uke-coach-v1` |
| Cache prefix | `uke-coach-` |
| Move code prefix | `UKECOACH1:` (the move-to-another-device code; no backup system) |
| Lesson names (saved in `done`) | `meet`, `hold`, `press`, `strum`, `c-am`, `f-g`, `change`, `song` |

## Decisions

- **Name:** checked Dec 2026. No app called Uke Coach turned up; the closest is Roadie Coach, which is different enough.
- **Copies:** website only for now. An Android build may come later, if the owner asks. No Claude copy (retired for all apps, Nov 2026).
- **Sounds are made in code** (Web Audio), so there are no audio files and no outside requests.
- **Songs only from before 1929** (public domain). Never modern lyrics.
- **SHA-1 repo:** SHA-256 is still a GitHub preview and may not work with Pages or Actions.
- **About is a screen, not a tab.** An About button at the top opens it; Back or Esc closes it. It also holds text size, the Home Screen steps and the move code, since there's no settings tab. Tabs use `aria-current="page"` (not ARIA tabs), so no tab is marked while About shows.
- **Text size is saved as 1, 2 or 3** (normal, large, extra large), not a scale number.
- **Saving keeps fields it doesn't know,** so an older open copy can't wipe a newer version's settings. Since 1.0.1 that includes ticks for lessons it doesn't know: they're kept in `done` after its own (`otherDone()`), only as short lesson-style names, once each, at most 100, and never shown or counted. A move code still carries only the lessons this version knows. `__proto__`, `constructor` and `prototype` are never copied.
- **Look:** koa brown and warm gold, so it's told apart from Till Payday's teal and Ownsight's terracotta. The icon is a dark brown ukulele on gold. Same built-in fonts as Till Payday and Ownsight.
- **CodeQL's "Bad HTML filtering regexp" on `rebuild.py` is a false positive** (dismissed Dec 3, 2026, in this repo and Ownsight's). The `<script>` pattern only finds the app's own inline scripts to fingerprint them for the privacy lock; no outside HTML goes through it, and the toolkit's `lock.py` uses the same one. CodeQL opens a new alert when that line moves, so dismiss it the same way ("False positive", with that reason).
- **`el()` came in with stage 2,** with `svgEl()`, its twin for drawings. The self-test link in About came with 1.0.0.
- **Chords in v1:** the 13 common ones (owner's pick, Dec 3, 2026): C, Am, F and G under "Start with these", then G7, C7, A7, D, Dm, Em, A, E7 and B♭. D7 is left out for now: charts show different shapes for it, most with a barre.
- **Fingerings were checked** against a published chord chart (muted.io, Dec 2026). The tests check every chord strums exactly its notes.
- **Tapping a chord only shows it** (owner's pick): Strum and Pluck play it, so browsing in public stays quiet.
- **Sound plays even in silent mode** (Claude's recommendation when the owner asked, Dec 3, 2026): before playing, the app sets `navigator.audioSession.type = "playback"` (iOS 17 and later). Music in another app may pause. On older iPhones the switch still decides, and a hint under the buttons says so.
- **Notes are oscillators with a plucked-string tone,** not sound files, so every note is exactly in tune. Strums and the beat reuse `playNote()`.
- **Left-handed mirrors the drawing only:** the A string goes on the left, but the steps still name G, C, E and A, and a strum still starts on the G string. It flips the Strum tab's small diagrams and the lesson pictures of chords too.
- **No tuner** (owner's call, Dec 3, 2026, in 0.4.0): the whole Tune tab went, with everything tied to it (the mic tuner, tune by ear, Low G). It was built and tested in 0.3.0, and the `v0.3.0` tag keeps that code if it's ever wanted back. Saved `tuning` from 0.3.0 isn't read any more, but it's kept when saving. Lesson 1 tells people to tune with a clip-on tuner or a tuner app. Three tabs now, Chords first; the Home Screen card moved to Chords.
- **Moving pictures everywhere** (owner's pick, Dec 3, 2026: Chords, Strum, Learn and small touches, plus a how-to-strum guide): drawn in code (SVG, CSS keyframes and the Web Animations API), not GIF files, so they're tiny, sharp and follow dark mode. Nothing flashes. Finger dots press on one at a time, strings shake while they ring, screens slide in and buttons press in. The lesson loops have a Pause button (WCAG 2.2.2).
- **Reduce Motion:** nothing moves by itself. Loops wait for Play, the Strum arrow points instead of travelling, and finger dots and strings stay still (the sound still plays). Code-made motion goes through `motion()`, which checks it; a CSS rule stops every CSS animation except a loop someone started (`.loop[data-user]`).
- **Strum patterns:** All downs, Down-ups, Down down-up and the island strum, as 8 half-beat slots (1 & 2 & 3 & 4 &). A miss is shown as a dot: the hand still moves, it just doesn't touch the strings.
- **The beat stays steady:** the player plans clicks and strums 0.12 seconds ahead on the Web Audio clock, and the screen follows what's heard. A click on each beat, higher on 1. A down strum starts on the G string, an up strum on the A string and a little softer.
- **Strumming techniques** (owner's pick, Dec 4, 2026): thumb strum, chuck, palm mute and triplet strum, plus fan strum, fingerpicking, a swing switch, and the owner's own two-nail strum: down with the middle fingernail, up with the thumbnail, both angled. That's close to Jake Shimabukuro's nail-down, thumbnail-up strum, with the middle finger instead of the index. They sit on Strum as a second group of choices, Techniques, and play along like the rhythms (the owner's pick over a Hear it button or new lessons). Each has a moving picture made from its own strokes, short steps, finger letters under the arrows with a key, and its own sound. The steps were checked against published guides (Dec 2026): Cool Hand Uke (thumb, roll and muffled strums), UkuTabs (the chuck, swing, and one finger per string for picking), Jake Shimabukuro on MasterClass (palm muting, nail-down and thumbnail-up) and Ukulele Go (the triplet: index down, thumb down, index up).
- **Technique sounds** are the same plucked notes with a few settings changed: a thumb is softer, warmer and brushes slower; nails are brighter; a chuck is the 4 strings cut short (0.07 seconds) with a dull tone; a palm mute rings 0.2 seconds; a fan strum is 4 strums 35 ms apart, getting louder; a plucked string rings longer (4 times the half beat). A real chuck is more of a slap, so the code only gets close.
- **The triplet strum is 12 slots** (3 a beat, counted 1 & a), and its drill counts down over beats 3 and 4 like the others. Fingerpicking shows the 4 strings face on instead of the arrow, mirrored for left-handed players like the chord diagrams. The technique pictures are side views like How to strum, so they aren't mirrored.
- **Swing** makes each down last twice as long as the up after it (UkuTabs' wording), and only changes patterns of 8 half beats. Like the pattern and chord picks, it isn't saved. Picking a pattern or switching swing while it plays starts again from the top of a bar.
- **In Step by step, plucked strings ring on** into the next pluck. Strums still stop the last one, as before.
- **The relaxed mode is Step by step:** no beat at all, one tap per strum or miss, with each step said in words. Speed also goes down to 40.
- **Speed** is 40 to 160 beats a minute in steps of 5, saved as `tempo`. Pattern, chord picks, the drill and Play the chord aren't saved; they start fresh.
- **The chord-change drill** switches between two chords every bar. The next chord shows all bar, with "in 2" and "in 1" over the last two beats, and screen readers hear each change.
- **Lessons:** 8, from meeting the uke to a first song, each with a moving picture (the song has its sheet instead), steps, Listen and a Try it button where it fits. "I've done this lesson" saves its name in `done`, in lesson order. Lesson names never change, or people lose their ticks.
- **Listen works like Study Coach's** (`speechSynthesis`, rate 0.95, en-US), and it picks an English voice that runs on the device when there is one, since some browsers also offer voices from a server. It stops on leaving the lesson, the tab or the app.
- **First song: Twinkle, Twinkle, Little Star** (owner's pick, Dec 3, 2026): words by Jane Taylor, 1806. C, F, G and Am, 2 down strums per chord. Am sits under "world so" and "in the", where the tune's E fits it. Play along gives 4 clicks first, then strums and lights each chord in time, at the Strum tab's speed.
- **The self-test checks what the app does, not a copy of its logic** (1.0.0). Unlike Ownsight's, there are no logic markers: the app's working parts sit next to its screens and sound, so the runner taps through the real app (on its own storage) and writes down every sound it asks for. Then it checks the chords, notes and timing against its own chord chart, note-frequency table, patterns and song, written out separately. Checking what's actually played catches more than copying functions out.
- **The self-test is silent** (the owner's Done when line, Dec 3, 2026). It stands in for Web Audio, the iPhone audio session, read aloud and the clipboard, so nothing plays, nothing is read out and the person's music isn't paused. Its sound stand-in runs on a clock it can speed up, so the song plays along in under 2 seconds with every note's planned time still exact.
- **The self-test reloads itself** to check saved settings, since the app only reads them when it opens. It keeps its place in session storage (`uke-coach-selftest-v1-run`): a fresh start, the main checks, 9 kinds of saved settings (from 0.1 to 0.4.0, a newer version, damaged, wrong values and booby traps), then the report on a clean page.
- **The self-test's storage guard puts the real settings back.** If the self-test page ever saved under the real name (`rebuild.py` broken, say), the guard's one text size tap would land in the real settings. It then stops and writes them back exactly as they were. That's the only time the self-test writes to them.
- **The move code** (owner's idea, Dec 3, 2026): `UKECOACH1:` plus the settings as base64 JSON (`app`, `v`, `textSize`, `hand`, `tempo`, `done`). Whether the Home Screen card was dismissed stays with each device. Pasted codes go through the toolkit's `parseBackup()`, then a fresh object from known fields only, then a two-tap confirm (it resets after 10 seconds or any edit). Copying happens only on a tap; if it's blocked, the code shows to copy by hand. No automatic sync: that would need accounts and a server.

## The plan

Bottom tabs: **Chords · Strum · Learn**, plus an About screen.

- **Chords:** finger diagrams for the common chords, finger numbers, a text version for screen readers, strum or pluck to hear it, and a left-handed flip.
- **Strum:** how to strum, patterns and techniques with a moving arrow and a beat, speed, swing, Step by step, and the chord-change drill.
- **Learn:** 8 short lessons up to Twinkle, Twinkle, with moving pictures and Listen.
- **About:** version, official link, privacy promise, the move code, self-test link, "a one-person volunteer project, built with help from AI", "not a replacement for a real teacher", and the feedback address.

What it saves, under `uke-coach-v1`:

```json
{ "v": 1, "hand": "right", "tempo": 80, "textSize": 1, "installDone": false, "done": [] }
```

Each field is checked when read.

### Security plan review

- **Worth protecting:** people who use it (maybe kids), the owner's anonymity, and the other apps' data on the shared address.
- **Build in:** the privacy lock (`default-src 'none'`, `connect-src 'none'`), the referrer tag, `el()`, prefixed storage and cache names, never clearing all storage or caches, `parseBackup()` and a two-tap confirm for the move code, `SECURITY.md`, `.gitignore`, and the pinned Actions header for the tag workflow.
- **Avoid:** outside audio, fonts or CDNs; analytics; modern song lyrics.

### Re-check while building (iPhone)

- Silent mode: checked on the owner's iPhone (Dec 3, 2026, 0.2.0): Strum plays with silent mode on.
- The Listen voice in the Home Screen app.
- The beat's timing and the strum arrow on a real phone, and how the motion feels (and Reduce Motion).

## Stages

1. **Shell** (0.1.x): installable, offline, both themes, safe areas, version shown, privacy lock on, About.
2. **Chords** (0.2.0), with left-handed mode.
3. **Tuner** (0.3.0), removed in 0.4.0 at the owner's request.
4. and 5. **Strum, Lessons, the move code and motion everywhere** (0.4.0), built in one go at the owner's request.
6. **Self-test and first release** (1.0.0, app-test-release Part 9).
7. **Strumming techniques** (1.1.0), at the owner's request.

## Where things stand (Dec 4, 2026)

- **1.1.0 is live:** 7 strumming techniques and a swing switch on Strum. 1.0.1 kept ticks for lessons a version doesn't know, and 1.0.0 was the first full release, with the self-test. Not shared yet.
- **Tested** (CHANGELOG.md has the details): in 1.1.0, the self-test passed at 3 sizes, 883 checks each, and caught 8 of 8 bugs planted in the technique code. The accessibility checker found nothing on every screen, every technique, every lesson and the self-test page, and axe found nothing on the playing states and the self-test's report. Earlier, 1.0.1's self-test caught 3 of 3 planted bugs and 1.0.0's caught 20 of 20.
- **Checked on the owner's iPhone:** stage 1 (0.1.1) and stage 2 (0.2.0) passed on Dec 3, 2026. Stage 3's check was dropped with the tuner. 0.4.0's check was folded into 1.0's, and 1.0's into 1.1.0's, since the owner hadn't done the rest of it yet (Dec 4, 2026). 1.0.1's self-test passed on the owner's iPhone, in the Home Screen app with Reduce Motion on (Dec 3, 2026: 607 checks in 10.4 seconds).
- **Not tested yet:** the iPhone check below, VoiceOver and the Listen voice on a real iPhone, how the technique sounds come out of a phone speaker, and the Android Install button (headless Chrome never offers one).
- **Tags:** `v0.1.0`, `v0.1.1`, `v0.2.0`, `v0.3.0`, `v0.4.0`, `v1.0.0` and `v1.0.1` are on GitHub (added by the "Tag new versions" workflow; every run passed). `v1.1.0` is added when this version reaches main.
- **GitHub settings** match Ownsight's (checked Dec 3, 2026): Advanced Security from the org (private vulnerability reporting, Dependabot alerts and security updates, CodeQL default setup, secret scanning with push protection), Actions (pinned SHAs, read-only token) and General.
- The repo is on the monthly app security sweep's list (added Dec 3, 2026).

## Next up

- **The iPhone check for 1.1.0** (on the live site, in the Home Screen app; 1.0's lines are folded in, since the owner hadn't done them yet). Done when:
  1. In About, tap Run the self-test: it taps through Uke Coach by itself, silently, shows PASSED with a report you can copy or email, and your ticks and settings are still there after.
  2. About says Version 1.1.0 with no "early test version", and it still opens offline from the Home Screen.
  3. The app opens on Chords with 3 tabs (Chords, Strum, Learn), and nothing about a tuner or the mic is left, About included.
  4. Tap a chord: the finger dots press on one at a time. Tap Strum it: the strings shake while it rings. With Reduce Motion on, it all stays still and still works.
  5. Pick a pattern and tap Play: the big arrow moves down and up with the beat and the chord strums along. Slide the tempo and it speeds up or slows down. Step by step lets you tap through it with no timing.
  6. How to strum shows a hand moving across the strings. In the chord-change drill, it shows which chord is next before it changes.
  7. Open a lesson: its moving picture plays, Pause stops it, Listen reads it out loud, and "I've done this lesson" is still ticked after reopening.
  8. Copy the move code in Safari, paste it into the Home Screen app, and your lessons and settings come along.
  9. On Strum, pick a technique: a moving picture shows how your hand does it, the steps say how, and Play lets you hear it with the beat at your speed (Step by step too).
  10. With Reduce Motion on, nothing moves by itself, and every technique still plays and is explained in words.
- Then record the iPhone results (and the self-test's report) in CHANGELOG.md, this file and README.md's **Tested on** table.
