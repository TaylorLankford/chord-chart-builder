# Chord Chart Builder

A chord chart editor that runs in your browser and installs like an app on a computer, iPad or phone. Paste or import lyrics, click chords onto the exact syllable, transpose, export clean PDFs, and perform from a setlist with a page-turn pedal.

**Open the app:** https://taylorlankford.github.io/chord-chart-builder/

It works offline once it's been opened, and it's free. No songs or lyrics are stored in this repository.

---

## What it does

- **Build charts fast.** Type a title, paste lyrics, and click **Build song**. Labels like "Verse 1" or "Chorus" become sections. Paste a chart with chords above the lyrics (or ChordPro text) and the chords come in too.
- **Place chords precisely.** Click a letter to put a chord right over it, or a space to put it between words. Drag chords to move them. Hyphens only appear where you split a word (Ctrl+click a letter).
- **Sections and song order.** Color-coded section badges, drag-to-reorder, and a song order strip (V1 C V2 C) for repeats. Add instructions ("band out"), key change markers, and bar/repeat rows.
- **Transpose and numerals.** Move every chord by half steps or pick a new key. Optional Roman numerals. **Simplify** shows plain chords (Em7 becomes Em) without changing the song.
- **Import what you already have.** PDF, Word (.docx), SongSelect and OnSong text, ChordPro and plain text. Drag files onto the window.
- **Export PDFs.** Live preview with fonts, sizes, columns and margins. Save your settings as a "look" and reuse it. The PDFs are ready to upload to a Planning Center song library.
- **Library.** Search by title, artist or lyrics, jump A–Z, filter by category, and star favorites.
- **Setlists and Perform mode.** Build a set, set each song's key for that set, then play it full screen. A pedal press, a tap on the right side, or a swipe turns the page and moves on to the next song.
- **Send songs and setlists.** Share a link anyone can open to add a copy to their own library.

## Install it

Open https://taylorlankford.github.io/chord-chart-builder/ first, then:

| Device | How to install |
| --- | --- |
| Windows or Mac (Edge or Chrome) | Click the install icon at the right end of the address bar. |
| iPad or iPhone (Safari) | Tap **Share**, then **Add to Home Screen**. |
| Android (Chrome) | Tap the **⋮** menu, then **Install app**. |

It then opens from your Start menu, dock or home screen like any other app, with or without internet.

**Updates** arrive the next time you open the app. If you see "A new version is ready," close the app and open it again.

## Accounts and sync

- **No account needed.** Without one, your songs stay on the device you're using.
- **To sync between devices,** go to **Songs → Sign in or create account** and use an email and password. Sign in with the same account on each device. Any songs already on that device join your synced library.
- **Forgot your password?** Use **Forgot password?** in the same window.
- **Offline is fine.** Changes save on the device and catch up when you're back online.
- **Your library is private.** Only you can read or change the songs in your account.
- **Back up any time** with **Back up library** at the bottom of Songs. Import that file to restore it.

## Sending songs and setlists

You need to be signed in to send.

- **A song:** open it, then **Share → Send this song**. You get a link. Whoever opens it can add a copy to their library. Their copy is theirs to change; it doesn't touch yours.
- **A setlist:** in **Setlists**, click **Send** on the set.
- **The app itself:** **Share → Share this app**.

The Share menu can also **Copy ChordPro** (to paste into Planning Center, OnSong or an email) or **Save ChordPro file**.

## Using a page-turn pedal

Most Bluetooth page-turn pedals work, because they act like a keyboard.

- **Forward:** Right, Down, Page Down or Space
- **Back:** Left, Up or Page Up

In Perform mode, open **Display → Pedal check** to see which key your pedal sends. If it isn't recognized, try the pedal's mode button.

## Tips and troubleshooting

- Everything saves automatically. There's no Save button.
- The **Help** button on the Home screen has a searchable guide and a list of keyboard shortcuts.
- Scanned PDFs (photos of paper) and old .doc files can't be read. Save a .doc as .docx in Word first.
- After importing, give the chords a quick check. If a chart comes in wrong, send the original file to Taylor so the importer can learn that pattern.
- Please only add songs you have the right to use (for example, through your church's CCLI license).

---

## For developers

The site is served by GitHub Pages straight from `main`, so **anything merged to `main` goes live**. Make changes on a branch and open a pull request.

### Files

| Path | What it is |
| --- | --- |
| `index.html` | The built app (one file). Don't edit it by hand; rebuild it from the source. |
| `sw.js` | Service worker for offline use. Built from `tools/sw.template.js`. |
| `manifest.webmanifest`, `icons/` | Install details and app icons. |
| `firebase-config.js` | Firebase web settings for sync. These identify the project and aren't secret; access is controlled by the Firestore rules. |
| `fonts/` | Fonts embedded in exported PDFs (SIL Open Font License). |
| `vendor/` | jsPDF, JSZip, pdf.js and Firebase, shipped with the app so it works offline. |
| `tools/source.html` | The app source. |
| `tools/build.sh` | Builds `index.html` and `sw.js` from the source. |
| `tools/firestore.rules` | Firestore security rules (publish these in the Firebase console). |

### Building

```sh
tools/build.sh tools/source.html <outdir>
```

The script expects `fonts/` and `vendor/` next to the source file. It stamps a version hash into `sw.js` so installed copies pick up the update.

### Sync and sharing

- Firebase project with **Email/Password** sign-in and Cloud Firestore.
- Each person's library lives at `users/{uid}/...`, readable and writable only by that signed-in user.
- Sent songs and setlists live at `shares/{id}`. Anyone with the link can read one; only the signed-in sender can create or delete it.

### Rules for this repo

- **Never commit songs or lyrics.** Most are copyrighted. Test with public-domain material only.
- Keep the repo public; GitHub Pages hosting on the free plan requires it.
