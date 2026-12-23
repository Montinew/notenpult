# Notenpult – User Manual

*[Deutsche Version](../de/ANLEITUNG.md)*

Notenpult ("music stand" in German) shows your piano sheet music on the computer, listens to what you play on a connected digital piano, and turns the page for you. It can play pieces back and can show a keyboard with fingerings.

## Contents

1. [Installation](#installation)
2. [Language](#language)
3. [Connecting a digital piano](#connecting-a-digital-piano)
4. [The window at a glance](#the-window-at-a-glance)
5. [Adding scores](#adding-scores)
6. [Library and categories](#library-and-categories)
7. [Following and page turning](#following-and-page-turning)
8. [Two devices](#two-devices)
9. [Playback](#playback)
10. [Keyboard and fingerings](#keyboard-and-fingerings)
11. [Test keyboard (without a piano)](#test-keyboard-without-a-piano)
12. [Keyboard shortcuts](#keyboard-shortcuts)
13. [Troubleshooting](#troubleshooting)
14. [Uninstalling](#uninstalling)
15. [Privacy](#privacy)

---

## Installation

The installers are on the [Releases](../../../../releases/latest) page under "Assets".

### Windows

1. Download `Notenpult-Setup-<version>.exe` and run it.
2. Windows will probably show a blue message: **"Windows protected your PC"**. This happens because Notenpult is not signed with a paid certificate. Click **"More info"**, then **"Run anyway"**.
3. Follow the setup wizard. You can choose the installation folder. No administrator rights are needed; Notenpult is installed for your user account only.
4. Afterwards you will find Notenpult in the Start menu and as a shortcut on the desktop.

Setup registers Notenpult for `.mscz`, `.mxl` and `.musicxml` files. Double-click such a file to open it in Notenpult (or use "Open with" if another program already handles that type).

### macOS

1. Download `Notenpult-<version>-mac.dmg` and double-click it.
2. Drag **Notenpult** into the **Applications** folder.
3. The first time you start it, macOS blocks the app because it is not notarized by Apple. To open it anyway:
   - **macOS 12 to 14:** In Finder, go to Applications, right-click (or Control-click) **Notenpult**, choose **"Open"**, then click **"Open"** again in the dialog.
   - **macOS 15 and later:** Start Notenpult once normally and close the message. Then open **System Settings → Privacy & Security**, scroll down and click **"Open Anyway"** next to Notenpult. Confirm with your password.
4. From then on, Notenpult starts normally.

If macOS instead says the app **"is damaged and can't be opened"**, run this command in the **Terminal** app, then start Notenpult again:

```
xattr -dr com.apple.quarantine /Applications/Notenpult.app
```

The command only removes the download flag that macOS attaches to downloaded files.

---

## Language

Notenpult is available in English and German. On a German-language system it starts in German, otherwise in English. To switch, open the help (**?** at the top right) and click **Deutsch** or **English** at the top right of the help window. Notenpult remembers your choice.

The bottom of the help window shows the version number and two links:

- **Licenses** opens the license texts of the third-party components (`THIRD_PARTY_LICENSES.txt`).
- **Log folder** opens the folder with the log files (see [Reporting a problem](#reporting-a-problem-the-log)).

This manual uses the English names of buttons and settings. The German names are in the [German manual](../de/ANLEITUNG.md).

---

## Connecting a digital piano

To follow your playing, Notenpult needs a digital piano or keyboard with **USB-MIDI**. Most recent digital pianos have a USB type B port for this ("USB to Host"), the same kind as on a printer.

1. Connect the piano to the computer with a USB cable and switch it on.
2. The dot at the top right of Notenpult turns **green** and shows the device name. "no MIDI device" means nothing is connected yet.

You can connect or switch off the piano while Notenpult is running. Notenpult briefly shows "… connected" or "… disconnected".

Some pianos need a driver from the manufacturer on Windows (for example Yamaha's "Steinberg USB Driver"); most work without one. Bluetooth MIDI is not officially supported.

You can use Notenpult without a piano too: to view scores, for playback through the speakers, and with the [test keyboard](#test-keyboard-without-a-piano).

---

## The window at a glance

![Main window](../img/en/main.png)

The bar at the top, from left to right:

| Item | Meaning |
|---|---|
| **☰ Scores** | opens the library with all pieces |
| Title, bar | the open piece and the current bar (measure) |
| **Hand** | which hand (or part) you play yourself |
| **Detect** | how complete a chord must be: loose, medium, strict |
| **Page turn** | half page, or turn at the last or the second-to-last line |
| **Fingering** | show or hide printed fingerings |
| **View** | light (black notes on cream) or dark (cream notes on black) |
| **Follow** | following on/off |
| **▶**, tempo slider, **Playback**, **Sound** | start/stop playback, base tempo, what is played, where it sounds |
| **−** / **+** | smaller / larger notation |
| **🎹** | keyboard with fingerings |
| **⌨** | test keyboard (computer keyboard as a piano) |
| **📡** | more devices: a tablet or second computer shows the next page; optionally a browser is the main device |
| **📖** | book view: two pages side by side (also <kbd>B</kbd>) |
| **⛶** | full screen (also <kbd>F11</kbd>) |
| **⚙** | settings menu (only in a narrow window, see below) |
| **?** | help, language switch, version, licenses, log folder |
| Dot with name | MIDI status: green = piano connected, "no MIDI device" = nothing connected |

At the bottom, **Played:** lists the notes you played last. On the right there is a status line (for example tempo, dynamics and pedal during playback), and the **Log** checkbox for troubleshooting.

**Narrow window:** if the window is too narrow for the whole toolbar, the settings **Hand**, **Detect**, **Page turn**, **Fingering**, **View**, **Playback** and **Sound** move into a menu behind the **⚙** button (tooltip "Settings"). Click **⚙** to open it. In a wide window or in full screen they are shown directly in the toolbar again.

---

## Adding scores

Notenpult reads two kinds of score files:

- **MusicXML** (`.musicxml`, `.mxl`, also `.xml`): the exchange format that almost every notation program can export. Always works.
- **MuseScore** (`.mscz`): works if [MuseScore](https://musescore.org/download) (free) is installed on the same computer. Notenpult uses MuseScore in the background to read the file. The first time you open a piece this takes a few seconds.

### Adding files to the library

- **Drag and drop:** drag one or more files from Explorer or Finder into the Notenpult window.
- **File …:** click **☰ Scores**, then **File …**, and choose the files.

Either way, Notenpult copies the files into your [score folder](#the-score-folder) and opens the first piece right away. The original stays where it was.

If you open a score file by **double-clicking** it in Explorer or Finder, Notenpult only displays it and does not copy it. To keep it in the library, drag it into the window.

### Scores from other programs

Export the piece from your notation program as MusicXML:

| Program | Menu |
|---|---|
| MuseScore | use the `.mscz` directly, or File → Export → MusicXML |
| Sibelius | File → Export → MusicXML |
| Finale | File → Export → MusicXML |
| Dorico | File → Export → MusicXML |

Exact menu names can vary between program versions.

### Where to find scores

Free scores in MusicXML or MuseScore format are available, for example, from:

- [IMSLP](https://imslp.org) – mostly classical public-domain works (often PDF only, sometimes MusicXML)
- [Mutopia Project](https://www.mutopiaproject.org) – free editions of classical music
- [MuseScore.com](https://musescore.com) – many arrangements by users in `.mscz` format

Please respect copyright: not everything online is free to use. Works by composers who died more than 70 years ago are usually in the public domain, but a modern edition or arrangement may still be protected. The license is usually stated on the download page.

Notenpult cannot read PDF files or photos of sheet music. These first need music recognition (for example MuseScore's PDF import), and the result saved as MusicXML.

---

## Library and categories

![Library](../img/en/library.png)

Click **☰ Scores** (or press <kbd>N</kbd>) to open the library.

- **Search …**: type part of a title or folder name. <kbd>Enter</kbd> opens the first match.
- Click a **folder** to open or close it. Notenpult remembers which folders are open. The number on the right is the number of pieces inside.
- Click a piece to open it. At the next start, Notenpult reopens the piece you played last.

### ♪ Examples

**♪ Examples (included)** contains pieces to try out, in three levels: **Easy**, **Intermediate** and **Advanced**. They are public-domain melodies and piano works; the piano arrangements were written for Notenpult and are released under CC0 (free to use). The examples are read-only.

### The score folder

Your own pieces are kept in an ordinary folder on your computer:

- Default: **Documents\Notenpult** (Windows) or **Documents/Notenpult** (macOS).
- The bottom of the library shows which folder is in use ("Score folder: …"). Click **change** next to it to pick another one, for example a folder in your cloud storage.
- The **Folder** button opens the score folder in Explorer or Finder.

### Categories

**Subfolders of the score folder become categories in the library.** For example, create the folders "Classical", "Pop" and "Lessons" and move your files into them. Nested subfolders work too.

- Newly imported files always go to the top level. Sort them into folders afterwards in Explorer or Finder.
- A folder that contains exactly one piece is shown as a single entry with the folder's name.
- Underscores in file names are shown as spaces.
- If several versions with the same name sit side by side (such as `Piece.mscz` and `Piece.musicxml`), Notenpult shows only one of them.
- Folders whose names start with a dot are hidden.

### Editing pieces in MuseScore

You can open and change a `.mscz` file in the score folder in MuseScore at any time. After saving, reopen the library in Notenpult and select the piece again; Notenpult then reads it anew.

### MuseScore

The bottom of the library shows whether MuseScore was found. Notenpult looks in the usual installation locations (MuseScore 4 and MuseScore Studio, also MuseScore 3).

- **"MuseScore: found"**: everything is ready. **choose another** lets you use a different MuseScore installation.
- **MuseScore not found:** `.mscz` files are then not listed. **Download** takes you to the MuseScore download page. If MuseScore is installed in an unusual place, use **Locate program …** to point Notenpult to it (Windows: `MuseScore4.exe`, macOS: the MuseScore app).

---

## Following and page turning

1. Open a piece.
2. Just start playing. The **blue marker** waits for the notes at its position and moves on as soon as you have played them.
3. When you reach the last visible line, the page turns: the current line moves to the top.

**Starting over:** click in the score; the marker jumps to that bar. <kbd>Home</kbd> goes to the beginning, <kbd>→</kbd> / <kbd>←</kbd> move one step forward or back.

**Wrong notes** are ignored. The marker waits for the right note ("strict") or jumps ahead to the next matching notes ("loose" and "medium").

### Settings

The settings are in the toolbar at the top. In a narrow window, **Hand**, **Detect**, **Page turn**, **Fingering**, **View**, **Playback** and **Sound** are in the menu behind **⚙** instead.

**Hand** – what you play yourself. The marker only waits for these notes:

- "both hands", "right", "left"
- "both + accompaniment" and "accompaniment only": for pieces with an additional part, for example a second player in a duet or a vocal or instrumental line above the piano staves

Options the piece does not have are greyed out.

**Detect** – how many notes of a chord or beat must be played before the marker moves on:

- **loose (1 note):** one note is enough. Good for beginners and practice; skipped notes are passed over.
- **medium (half):** half of the notes are enough.
- **strict (all):** the marker always waits until every note at its position has been played and never moves on by itself. If one hand runs ahead, Notenpult remembers its notes in advance. Striking the same note again does not count twice.

**Page turn** – three options:
- **Half page** (default): when you reach the last visible line, it stays where it is. The lines that follow appear at the top, over the lines you have already played, separated by a blue line. You can read ahead and nothing jumps. When the cursor gets there, the page moves on seamlessly. If there is no room for a whole line above the current one, Notenpult turns as with "at the last line". Click the inserted lines to hide them.
- **At the last line**: as soon as you start the last visible line, it moves to the top.
- **At the second-to-last line**: the same, one line earlier. The difference only shows when at least three lines of music fit on the screen.

**Fingering** – show or hide printed fingerings in the score. The keyboard (🎹) still shows the fingers.

**View** – *light*: black notes on a soft cream instead of glaring white. *dark*: cream notes on black, easy on the eyes in a dark room. With more devices (📡) you choose the view on the main device and all next pages follow it; the picture page for e-readers stays black on white or white on black. The dark mode of a tablet or browser no longer changes the score.

**Follow** – when switched off, the marker stays put and you turn pages by hand.

Notenpult remembers these settings.

### Turning pages by hand

- <kbd>Page Down</kbd> / <kbd>Space</kbd>: next page, <kbd>Page Up</kbd>: previous page
- **Left pedal** (soft/una corda) on the digital piano: next page, if your piano sends this pedal over MIDI
- **−** / **+** changes the notation size, and with it how many lines fit on the screen

### Book view

With **📖** (or <kbd>B</kbd>) Notenpult shows two pages side by side, like an open music book. This is worthwhile on wide screens and in full screen.

- The page with the cursor stays where it is, and the next page is always shown beside it.
- When you start the right page, the left one changes to the page after. You can always read ahead, and the page you are playing never jumps.
- Clicking the other page moves the cursor to its beginning. <kbd>Page Down</kbd>/<kbd>Page Up</kbd>, Space, the mouse wheel and the left pedal turn page by page.
- The **Page turn** setting does not apply in book view. **−** / **+** decides how many lines fit on a page.

---

## Two devices

Instead of squeezing two pages onto one screen, you can put a second device next to it: a tablet, an iPad or a second laptop. Together they form an open music book. Nothing needs to be installed on the second device; a web browser is enough.

Setting it up:

1. Both devices must be on the **same Wi-Fi**.
2. In Notenpult, click **📡** and switch on **Allow more devices**.
3. The first time, the firewall asks whether Notenpult may be reached on the network. Allow it for **private networks**. On the Mac you are asked whether Notenpult may accept incoming connections: **Allow**.
4. On the second device, point the camera at the QR code or open the address shown in a browser.
5. In Notenpult, choose whether this computer shows the **left** or the **right** page. The other device automatically shows the other one.

How it works:

- The digital piano stays connected to the computer running Notenpult. Following, playback and all settings happen there.
- As in book view, the page with the cursor stays put and the next page is already waiting on the other device. The cursor moves across both devices.
- Tapping into the score on the second device moves the cursor there. You can also open a piece via **☰ Scores** on the second device; it then opens on both.
- Both devices use the same line breaks, so on a narrower device the music looks smaller. Use **−** / **+** on the computer to set the size for both.
- Each device uses its full screen height. Ideally, switch both to full screen (**⛶**).
- Notenpult keeps the computer's screen on while a piece is open. Browsers only let Notenpult keep the second device awake over a **secure connection (HTTPS)**, which you set up once (see below). Without it, set a longer time under Settings → Display & Brightness → Auto-Lock on iPhone and iPad.

**Setting up the secure connection (so the second device stays awake):**

1. In Notenpult, open **📡** and tap **“Keep iPhone/iPad awake? Secure connection (HTTPS)”**.
2. Scan the smaller QR code with the iPhone or iPad and open the page in **Safari**. On the iPhone, Chrome cannot install the certificate.
3. Follow the steps on the page: download the certificate, install it in Settings, switch it on under General → About → Certificate Trust Settings, then tap **Connect securely**.
4. Afterwards the normal QR code is enough: the device switches to the secure address (port 8767) by itself.
5. Safari only allows keeping the screen on after a tap. So tap **☀ Keep screen on** at the bottom. The button disappears once it works and comes back if Safari was in the background in between.

Notenpult creates the certificate itself on your computer. It is only good for addresses on your home network (192.168.…, 10.…, 172.16–31.…, *.local), not for websites on the internet. You can remove it at any time under Settings → General → VPN & Device Management. On Android it works the same way; the setup page names the right menu items there.
- Without the code in the address, nobody can get at your scores. **📡 → Create new code** invalidates old addresses. If you do not need the feature, switch **Allow more devices** off again.

**E-readers and older devices:** if the browser is too old for Notenpult, for example on an e-book reader such as the tolino, a simple picture page opens automatically. It shows the next page as an image, without the cursor, and updates it by itself when the page turns. Tap the right half of the image to turn forward, the left half to turn back. You can also open the simple page directly: in the address, replace `/?k=` with `/bild?k=`. Set a long standby time on the e-reader, or it will go to sleep while you play.

### Three devices: Notenpult as a server only

The computer running Notenpult does not have to stand at the piano. In **Server only** mode it just provides the scores, and two browsers form the music book: the **main device** with the piano and the **next page**. The devices’ operating system does not matter, as long as the browser can do everything.

1. In Notenpult, open **📡** and under **Mode** choose “Server only – the main device is a browser (three devices)”. The window now shows two QR codes and the connected devices. In this mode the computer does not go to sleep.
2. Connect the digital piano via USB to the device that is to be the main device (tablet, laptop). Scan the **Main device** code there.
3. Scan the **Next page** code on the second device.

The main device needs a browser with **Web MIDI**: Chrome or Edge on Android, Windows, macOS or Linux. Web MIDI is only available over the **secure connection**, so set that up on the main device first (see above). The first time, Chrome asks whether the page may use MIDI devices: allow it. If you denied or dismissed the question, tap the icon at the left of the address bar → Permissions → **MIDI devices** → Allow, then reload the page. Safari on iPhone and iPad cannot do MIDI. On the iPad it works with a browser app that adds Web MIDI (for example “Web MIDI Browser”).

The main device has everything the app has: following, playback through the digital piano, tempo, keyboard and the computer’s library. A device can also become the main device later under **📡** (“Use this device as the main device”); the previous one then shows the next page. To play at the computer yourself again, switch **📡 → Mode** back to “This computer is the main device”.

---

## Playback

![Playback](../img/en/playback.png)

- **▶** (or <kbd>P</kbd>) plays from the marker. The marker moves along and pages turn. **■** stops.
- Clicking in the score during playback jumps there.
- The **tempo slider** sets the base tempo in quarter notes per minute (30 to 200). It starts at the tempo given in the score. Notenpult remembers your setting for each piece.
- The **Playback** selection next to it sets what is played: "everything", "both hands", "right only", "left only" or "accompaniment only". For example, let Notenpult play the left hand while you play the right hand yourself.
- The **Sound** selection sets where it sounds: **🎹** followed by your piano's name (via USB-MIDI, sounds best) or **💻 Computer speakers** (a simple built-in sound).
- In a narrow window, both selections are in the **⚙** menu.

Notenpult plays with expression, as written in the score: dynamics (pp to ff, sf, fp), crescendo and diminuendo (hairpins and "cresc."/"dim."), accents, staccato, tenuto and slurs, tempo changes, ritardando, accelerando and "a tempo", fermatas, and the pedal. On a digital piano the pedal is sent as the sustain pedal.

During playback, the bottom right shows what currently applies, for example "♩ = 72 · rit. · mf · cresc. · Pedal".

During playback, the notes you play yourself are not used for following.

How good playback sounds depends on the score file: if it has no dynamics or tempo marks, Notenpult plays evenly at a medium volume.

---

## Keyboard and fingerings

![Keyboard with fingerings](../img/en/keyboard.png)

**🎹** (or <kbd>K</kbd>) shows a keyboard at the bottom. It shows the notes at the marker, including notes still being held (pale):

- **blue** = right hand
- **orange** = left hand
- **grey** = accompaniment
- **green** = what you are pressing on the piano right now

The **number on the key** is the finger (1 = thumb to 5 = little finger):

- **filled circle:** fingering printed in the score
- **dashed circle:** fingering suggested by Notenpult from the hand position

Suggested fingerings take hand span, passing the thumb under, position changes and the printed fingerings into account. They are suggestions and do not replace your piano teacher's advice.

---

## Test keyboard (without a piano)

**⌨** (or <kbd>T</kbd>) turns the computer keyboard into a piano, so you can try Notenpult without a digital piano. The notes sound through the selected output and count for following.

On an English (QWERTY) keyboard:

| Key | A | W | S | E | D | F | T | G | Y | H | U | J | K | O | L | P | ; |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Note | C | C♯ | D | D♯ | E | F | F♯ | G | G♯ | A | A♯ | B | C | C♯ | D | D♯ | E |

- The middle letter row (A to K) are the white keys, the row above are the black keys, just like on a piano.
- <kbd>Z</kbd> / <kbd>X</kbd> (bottom left): one octave down / up. The row starts at middle C (C4).
- Notenpult uses the physical position of the keys, not their labels. On a German (QWERTZ) keyboard it is exactly the same keys, they are just labelled differently: G♯ is the key labelled Z, and octave down is the key labelled Y.
- While the test keyboard is on, letters act as piano keys, so the letter shortcuts (N, F, K, P …) do not work. Click **⌨** to switch it off.

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| <kbd>N</kbd> | open/close library |
| <kbd>F</kbd> | following on/off |
| <kbd>P</kbd> | play / stop |
| <kbd>K</kbd> | keyboard on/off |
| <kbd>T</kbd> | test keyboard on |
| <kbd>B</kbd> | book view on/off |
| <kbd>→</kbd> / <kbd>←</kbd> | marker one step forward/back |
| <kbd>Home</kbd> | go to the beginning |
| <kbd>Page Down</kbd> / <kbd>Space</kbd> | next page |
| <kbd>Page Up</kbd> | previous page |
| <kbd>+</kbd> / <kbd>−</kbd> | larger/smaller notation |
| <kbd>?</kbd> | help |
| <kbd>F11</kbd> | full screen on/off |
| <kbd>Esc</kbd> | close help or library, leave full screen |
| click in the score | move the marker there |
| left pedal on the piano | next page |

---

## Troubleshooting

### The second device does not connect

- Are both devices on the same Wi-Fi? Guest networks often keep devices apart.
- The firewall must allow Notenpult. On Windows: Settings → Privacy & security → Windows Security → Firewall & network protection → "Allow an app through firewall" → tick Notenpult for **Private**.
- If Notenpult shows several addresses (for example because of a VPN), try the others.
- "Port 8766 is already in use": is Notenpult running twice? Then close the other window. The secure connection also uses port 8767.

### The dot at the top right stays grey / "no MIDI device"

- Is the piano switched on and connected via its **USB port** (not a headphone or audio output)?
- Try another USB cable or another USB port on the computer. Some cables only charge and do not carry data.
- Close other programs that might be using the piano (for example the manufacturer's app). On Windows, a MIDI device can often be used by only one program at a time.
- On Windows: does your piano need a driver from the manufacturer? See the piano's manual.
- Restart Notenpult after the piano is connected and switched on.

### No sound from the piano during playback

- Check the **Sound** selection next to the tempo slider (or in the **⚙** menu): is **🎹** with your piano's name selected?
- Is the piano's volume turned up?
- For a test, switch to **💻 Computer speakers**.

### .mscz files do not appear in the library

- The bottom of the library then says "MuseScore not found". Install [MuseScore](https://musescore.org/download), or use **Locate program …** to show Notenpult where it is.
- Alternatively, save the piece as MusicXML in MuseScore (File → Export) and use that file.
- The first time a `.mscz` file is opened takes a little while, because MuseScore converts it in the background.

### The marker gets stuck

- With **Detect** set to "strict", the marker waits until every note at its position has really been played. Switch to **"loose"** or **"medium"** so it also moves on when a note is missing.
- Check the **Hand** setting: with "both hands" the marker also waits for the left hand.
- Click in the score where you want to continue, or press <kbd>→</kbd>.
- Ornaments, grace notes and very fast runs can confuse following. "loose" helps here.

### Pages turn too early or too late

- Set **Page turn** to "half page" (default) to see what comes next while you are still on the last line.
- Use **−** / **+** to change the notation size, so more or fewer lines fit on the screen.

### A piece looks wrong or will not open

Notenpult draws the notation itself, not MuseScore. Some symbols may therefore look different or be missing. If a file does not open at all, export it again as MusicXML from your notation program.

### Reporting a problem: the log

If following behaves oddly, a log helps to find the cause:

1. Tick **Log** at the bottom left.
2. Play the passage where the problem happens.
3. Untick **Log** again.

Notenpult writes every key press, every pedal and every following decision to a text file (one file per day, `notenpult-YYYY-MM-DD.log`).

To find the file, open the help (**?**) and click **Log folder** at the bottom. The folder opens in Explorer or Finder. For reference, the folder is:

- Windows: `%APPDATA%\Notenpult\logs`
- macOS: `~/Library/Application Support/Notenpult/logs`

Attach this file to your [bug report](../../../../issues/new?template=bug_report.md). The log only contains Notenpult data (notes played, bars, settings, piece name), nothing else from your computer.

---

## Uninstalling

### Windows

Open **Settings → Apps → Installed apps** (Windows 10: Apps & features), find **Notenpult** and choose **Uninstall**.

### macOS

Drag **Notenpult** from the Applications folder to the Trash.

### What is left behind

- **Your score folder** (default: Documents/Notenpult) is kept so you don't lose your scores. Delete it yourself if you no longer need it.
- **Settings, cache and logs** are in the app data folder. To remove everything, delete this folder:
  - Windows: `%APPDATA%\Notenpult`
  - macOS: `~/Library/Application Support/Notenpult`

---

## Privacy

- Notenpult needs **no internet connection** and **sends no data**: no statistics, no account, no ads, no automatic updates.
- Your scores, settings and logs stay on your computer.
- Only when you click a link (for example "Download" for MuseScore) does the page open in your web browser.
- Notenpult accesses MIDI devices to follow your playing and for playback. MIDI data is processed only inside the program and written to a file only if you switch on the log.
- For `.mscz` files, Notenpult runs the MuseScore installed on your computer in the background to convert the file.
- Only when you switch on **📡 Allow more devices** can Notenpult be reached on your local network, and even then only with the code from the address shown. The second device sees your list of scores and the scores themselves, nothing else. None of this goes to the internet. For the secure connection Notenpult creates its own certificate on your computer; it is only valid for addresses on your home network.

New versions are published on the [Releases](../../../../releases) page.
