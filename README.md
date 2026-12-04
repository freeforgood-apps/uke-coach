# Uke Coach

A free ukulele coach: tune up, find chords, strum along and learn the basics. Works on any phone or computer. No account, no ads, no tracking.

**Open the app:** https://freeforgood-apps.github.io/uke-coach/

**Early test version (0.3.0).** It installs, works offline, follows light and dark mode, and has the tuner and the chord finder. Strumming comes in the next update, then lessons. A self-test page you can run yourself comes with the first full release.

## Who it's for

Anyone picking up a ukulele, from total beginners and kids to left-handed players. It's for the moments you sit down to play: tuning up, looking up a chord, keeping the beat, or working through your first song. It's a practice helper, not a replacement for a real teacher.

## What's inside

- **Four tabs in thumb reach:** Tune, Chords, Strum and Learn. Tune and Chords are ready; the others say what's coming.
- **Tuner:** tap Listen and pluck a string. It names the string and says in plain words if it's a bit low, a bit high or in tune, with a needle to watch, and whether to tighten or loosen. Auto finds the nearest string, or pick one when a string is far out of tune (like new strings). No mic? Tap a string to hear its note and tune by ear.
- **Low G:** one switch for a uke with a thick low G string. The tuner listens for it, and the notes and chords play it. It's remembered.
- **Chords:** 13 common chords, starting with C, Am, F and G. Each has a finger diagram with finger numbers and open strings marked, the same steps in plain words, and buttons to hear it strummed or plucked one string at a time. Sounds are made on your device, and on iPhone (iOS 17 and later) they play even in silent mode.
- **Left-handed:** one switch flips every chord diagram, and it's remembered.
- **About screen:** the About button at the top has text size, Home Screen steps, the privacy promise and the feedback address.
- **Works offline:** after the first visit, it opens without internet.
- **Light and dark:** follows your device's setting.
- **Text size:** normal, large or extra large, on the About screen.
- **Privacy lock:** built into the page, so it can't send anything over the internet.
- **Coming next:** strumming patterns with a metronome and a chord-change drill, and about 8 short lessons up to a first song.

## Add it to your home screen

- **iPhone or iPad:** open the link in Safari → tap **Share** → **Add to Home Screen**
- **Android:** open the link in Chrome → tap **⋮** → **Install app** (or **Add to Home screen**)
- **Computer:** in Chrome or Edge, click the install icon at the right end of the address bar

On iPhone and iPad, the Home Screen app keeps its own settings and lessons, apart from Safari, so it's best to add it before you start. Safari can also clear saved data from websites you haven't opened in 7 days. The Home Screen app avoids that.

## Tested on

Results are tied to the version and date they were run. When the app changes, these results only describe the version listed.

| Version | Date | Browser and device | Result |
|---|---|---|---|
| 0.3.0 | Dec 3, 2026 | Chrome (Blink engine) on Linux, headless, with a stand-in mic playing plucked strings: phone, small phone with extra large text, iPad with large text and desktop sizes, in light and dark | ✓ Passed, 554 browser checks and 8 tuner logic tests |
| 0.2.0 | Dec 3, 2026 | Chrome (Blink engine) on Linux, headless: phone, small phone with extra large text, iPad with large text and desktop sizes, in light and dark | ✓ Passed, 761 automated checks |
| 0.1.1 | Dec 3, 2026 | Chrome (Blink engine) on Linux, headless: phone, small phone with extra large text, iPad and desktop sizes, in light and dark | ✓ Passed, 194 automated checks |
| 0.1.0 | Dec 3, 2026 | Chrome (Blink engine) on Linux, headless: phone, small phone with extra large text, iPad and desktop sizes, in light and dark | ✓ Passed, 193 automated checks |

**What the automated checks cover:** the tuner reads every string's pitch within 1 cent, at both common sound rates, in tune and up to 3 half steps off, through noise and hum, without octave mistakes, and gives no reading for silence or plain noise; with a stand-in mic it names the right string, says low or high the right way round with the needle on the right side, hints when a low G string is heard with Low G off (or a high G with it on), and measures a picked string even when it's far off; the mic is asked for only on Listen, and turns off on Stop, on leaving the Tune tab, when the app is hidden, when a note plays and after a quiet minute, including when permission is still being asked; each mic problem (blocked, missing, busy) gets a plain message; screen readers hear a steady reading once, not over and over; each string's note plays at the right pitch for about 3 seconds, Low G plays and strums an octave lower and is remembered; every chord's diagram holds exactly that chord's notes, its fingers match a published chord chart, and its plain-words steps match the drawing; Strum and Pluck play the right notes in the right order, each within 3 cents of true pitch, and stop when you leave the tab or the app; left-handed flips every diagram and is remembered; the page loads with no errors; the privacy lock blocks outside requests, outside images and added scripts; each tab shows only its own screen; About opens and closes by tap, Back and Esc, with focus going back where it came from; the keyboard reaches every button; the Home Screen card and text size are kept after a reload; damaged or odd saved settings fall back safely; it still works when the device won't save; everything saves under the app's one name; it opens offline in light and dark with the version shown; an update clears only Uke Coach's own old offline copy; and nothing scrolls sideways or hides behind the tab bar. The accessibility checker (WCAG 2.2 AA) found nothing on all 4 tabs, the About screen, Chords with the help open and left-handed, and Tune listening, in tune, a bit low, with Low G and with a mic problem, at 4 sizes in light and dark.

Chrome's engine also powers Microsoft Edge, Chromebooks, Android phones, Samsung Internet, Brave and Opera. Safari's engine powers Safari and nearly every other browser on iPhone and iPad.

## Privacy

- No accounts, ads, analytics or tracking.
- Your settings stay on this device. Nothing is sent anywhere.
- A privacy lock built into the page stops it from sending anything over the internet, even if it tried.
- Everything Uke Coach needs, fonts included, comes from this one site.
- The tuner uses the mic only while you're listening on the Tune tab. The sound is checked right on your device, never recorded, saved or sent. The mic turns off when you tap Stop, leave the Tune tab or switch apps, and after a quiet minute.
- It collects nothing about anyone, since kids may use it too.
- Like any site, GitHub Pages logs visitors' IP addresses for security; see the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Accessibility

Buttons are at least 44 pixels tall, every button and tab has a spoken name, every chord diagram has the same steps in plain words (which screen readers read out), the tuner says its reading in words and screen readers hear each new reading, and the text size choice goes up to extra large. It follows light and dark mode and your device's Reduce Motion and higher contrast settings. Text contrast meets WCAG 2.2 AA in both themes (computed for every color pair), and everything works with a keyboard. It hasn't been checked with VoiceOver on a real iPhone yet. If anything is hard to use, please let us know (see Feedback below).

## Not a replacement for a teacher

Uke Coach is a practice helper. It's not a replacement for a real teacher.

## About the content

Uke Coach is built with help from AI (Claude, made by Anthropic). Every version is checked with automated tests before it goes live, and the results are listed above and in CHANGELOG.md. Chord fingerings are checked against a published chord chart, and the tests check that each chord holds the right notes. Songs in the lessons will only be ones from before 1929, which are free for everyone to use. Spot a mistake? Please tell us (see Feedback below).

## Feedback

Spotted a mistake, got stuck or have an idea? You don't need an account to reach us.

- **Email:** freeforgood-apps+uke@proton.me (private, no account needed)
- **GitHub:** open an issue in this repository's **Issues** tab (public, needs a free GitHub account)
- **In the app:** About → the email link

Uke Coach is a one-person volunteer project, so replies can take a while. Every message still helps, even if you don't hear back right away. Please don't include personal details you don't want to share.

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app in one file (about 263 KB, fonts included) |
| `sw.js` | Lets the app work offline after the first visit. Keep it next to `index.html` |
| `manifest.webmanifest` | The app's install details: name, icons and how it opens |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png` | The app icons |
| `rebuild.py` | Refreshes the privacy lock and sets the version after an edit |
| `README.md` | This page |
| `CHANGELOG.md` | What changed in each version, and how it was tested |
| `PROGRESS.md` | Where the project stands, and the rules for working on it |
| `how-to-update.md` | The steps for any change and release, and what must not break |
| `SECURITY.md` | How to report a security problem privately |
| `.gitignore` | Keeps private files, like keys, from being uploaded by mistake |
| `.github/workflows/tag-new-versions.yml` | Adds a version tag on GitHub whenever a new version reaches main |

## Updating the app

Follow [`how-to-update.md`](how-to-update.md), then upload the new files to this repository and commit. GitHub Pages updates the site within a minute or two, and everyone's saved settings carry over. After an update, add new rows to **Tested on**.

© 2026 Uke Coach
