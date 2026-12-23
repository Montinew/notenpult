# Changelog / Änderungen

**[English](#english) · [Deutsch](#deutsch)**

---

<a id="english"></a>
## English

### 1.3.1 – December 2026

- **View** light/dark: light shows black notes on a soft cream instead of glaring white; dark shows cream notes on black. Chosen on the main device, all connected devices follow.
- Fixed: with the dark mode of a tablet or browser (e.g. Galaxy Tab) the notes were black on black.
- The library now also shows scores in folder links inside the music folder (Windows junctions, symbolic links on Windows and macOS); links pointing back into themselves are skipped.

### 1.3.0 – December 2026

- **Three devices** (📡 → Mode “Server only”): Notenpult only provides the scores; a browser with Web MIDI (Chrome/Edge on Android, Windows, macOS, Linux; iPad with a Web MIDI browser app) is the main device with the piano – following, playback, library – and another browser shows the next page. The computer window shows the QR codes and the connected devices and keeps the computer from sleeping.
- A device can become the main device later; the previous one then shows the next page.

### 1.2.0 – December 2026

- **Two devices** (📡): a tablet, iPad or second laptop on the same Wi-Fi shows the next page in its browser; together with the computer it forms an open music book. Scan the QR code, nothing to install. The cursor moves across both devices; tapping into the score on the second device moves it there. Access only with the code in the address; off by default.
- E-readers and other devices with an old browser (e.g. tolino) get a simple picture page: the next page as an image, without the cursor; tap right/left to turn.
- The screen stays on while a piece is open – the keys of the digital piano do not count as input for the system.
- Secure connection (HTTPS) for the second device with Notenpult’s own certificate, set up once from the device: then the second device stays awake as well (tap ☀ Keep screen on).
- Fixed: the app sometimes did not detect the digital piano at startup.

### 1.1.1 – December 2026

- Help (**?**) now ends with **About Notenpult**: version, author, copyright, license and website. On the Mac also under Notenpult → About Notenpult.

### 1.1.0 – December 2026

- **Book view** (📖 or B): two pages side by side, like an open music book. The page with the cursor stays put; the next page is always shown beside it, so you can read ahead without anything jumping.

### 1.0.0 – December 2026

First public release for Windows 10/11 (x64) and macOS 12+ (Apple Silicon and Intel).

**Scores and library**
- Displays MusicXML (`.musicxml`, `.mxl`, `.xml`) directly, MuseScore files (`.mscz`) via an installed MuseScore 4, MuseScore Studio or MuseScore 3 (found automatically, or chosen by hand)
- Library as a folder tree: subfolders of the score folder become categories; search field
- Score folder defaults to Documents/Notenpult and can be changed
- Import by drag and drop or "File …" (copied into the score folder)
- Double-clicking `.mscz`, `.mxl` or `.musicxml` files opens them in Notenpult
- Included example pieces in three levels (easy, intermediate, advanced): public-domain works, own arrangements, CC0

**Following and page turning**
- Follows your playing on a USB-MIDI digital piano and turns the page: half-page turns (the next lines appear above the ones already played) or at the last / second-to-last line
- Printed fingerings can be hidden
- Choice of hand: both hands, right, left, both + accompaniment, accompaniment only
- Detection: loose (1 note), medium (half), strict (all notes; never skips by itself, remembers notes of a hand that runs ahead)
- Click in the score to jump; arrow keys, Page Up/Down, Space; left piano pedal turns the page

**Playback**
- Plays from the marker through the digital piano (MIDI) or the computer's speakers
- Follows the score's dynamics, hairpins, accents, articulation, tempo marks, ritardando/accelerando, fermatas and pedal
- Tempo slider (remembered per piece); play everything, both hands, one hand or the accompaniment only

**Keyboard and fingerings**
- On-screen keyboard showing the notes at the marker, coloured by hand, and the keys you press
- Printed fingerings plus automatically suggested fingerings for notes without one

**Other**
- Test keyboard: use the computer keyboard as a piano (by physical key position, works with QWERTZ and QWERTY)
- German and English user interface: German on German-language systems, English otherwise; switchable in the help ("Deutsch" / "English")
- Help shows the version number and links to the third-party licenses and the log folder
- Compact toolbar: in a narrow window, Hand, Detect, Page turn, Playback and Sound move into a ⚙ settings menu
- Full screen with the ⛶ button or F11
- Optional log of key presses and following decisions for troubleshooting
- Works fully offline; sends no data

---

<a id="deutsch"></a>
## Deutsch

### 1.3.1 – Dezember 2026

- **Ansicht** hell/dunkel: hell zeigt schwarze Noten auf zartem Creme statt grellem Weiß, dunkel cremefarbene Noten auf Schwarz. Gewählt am Hauptgerät, alle verbundenen Geräte übernehmen sie.
- Behoben: Im Dunkelmodus eines Tablets oder Browsers (z. B. Galaxy Tab) waren die Noten schwarz auf schwarz.
- Die Bibliothek zeigt jetzt auch Noten aus Ordner-Verknüpfungen im Notenordner (Junctions unter Windows, symbolische Links unter Windows und macOS); Verknüpfungen, die auf sich selbst zurückführen, werden übersprungen.

### 1.3.0 – Dezember 2026

- **Drei Geräte** (📡 → Betrieb „Nur Server“): Notenpult liefert nur die Noten; ein Browser mit Web-MIDI (Chrome/Edge auf Android, Windows, macOS, Linux; iPad mit einer Web-MIDI-Browser-App) ist das Hauptgerät mit Klavier – Mitverfolgen, Vorspielen, Bibliothek –, ein weiterer Browser zeigt die Folgeseite. Das Fenster am Computer zeigt die QR-Codes und die verbundenen Geräte und hält den Computer wach.
- Ein Gerät kann nachträglich Hauptgerät werden; das bisherige zeigt dann die Folgeseite.

### 1.2.0 – Dezember 2026

- **Zwei Geräte** (📡): Ein Tablet, iPad oder zweiter Laptop im selben WLAN zeigt im Browser die Folgeseite; zusammen mit dem Computer ergibt das ein aufgeschlagenes Notenbuch. QR-Code scannen, nichts installieren. Die Markierung läuft über beide Geräte, ein Tipp in die Noten auf dem zweiten Gerät setzt sie dorthin. Zugang nur mit dem Code in der Adresse; standardmäßig aus.
- E-Reader und andere Geräte mit altem Browser (z. B. tolino) bekommen eine einfache Bildseite: die Folgeseite als Bild, ohne Markierung; Tipp rechts/links blättert.
- Der Bildschirm bleibt an, solange ein Stück offen ist – Tasten am E-Piano zählen für das System nicht als Eingabe.
- Sichere Verbindung (HTTPS) für das zweite Gerät mit eigenem Zertifikat von Notenpult, einmal vom Gerät aus eingerichtet: Dann bleibt auch das zweite Gerät wach (☀ Bildschirm anlassen antippen).
- Behoben: Die App erkannte das E-Piano beim Start manchmal nicht.

### 1.1.1 – Dezember 2026

- Die Hilfe (**?**) endet jetzt mit **Über Notenpult**: Version, Autor, Copyright, Lizenz und Website. Auf dem Mac auch unter Notenpult → Über Notenpult.

### 1.1.0 – Dezember 2026

- **Buchansicht** (📖 oder B): zwei Seiten nebeneinander wie ein aufgeschlagenes Notenheft. Die Seite mit der Markierung bleibt stehen, daneben liegt immer schon die folgende, so dass du vorauslesen kannst, ohne dass etwas springt.

### 1.0.0 – Dezember 2026

Erste öffentliche Version für Windows 10/11 (x64) und macOS 12+ (Apple Silicon und Intel).

**Noten und Bibliothek**
- Zeigt MusicXML (`.musicxml`, `.mxl`, `.xml`) direkt an, MuseScore-Dateien (`.mscz`) über ein installiertes MuseScore 4, MuseScore Studio oder MuseScore 3 (wird automatisch gefunden oder von Hand gewählt)
- Bibliothek als Ordnerbaum: Unterordner des Notenordners werden zu Kategorien; Suchfeld
- Notenordner standardmäßig Dokumente/Notenpult, änderbar
- Import per Drag & Drop oder „Datei …“ (wird in den Notenordner kopiert)
- Doppelklick auf `.mscz`-, `.mxl`- oder `.musicxml`-Dateien öffnet sie in Notenpult
- Mitgelieferte Beispielstücke in drei Stufen (leicht, mittel, fortgeschritten): gemeinfreie Werke, eigene Sätze, CC0

**Mitverfolgen und Umblättern**
- Verfolgt das Spiel auf einem USB-MIDI-E-Piano mit und blättert um: als Halbseite (die nächsten Zeilen erscheinen über den schon gespielten) oder bei der letzten / vorletzten Zeile
- Gedruckte Fingersätze lassen sich ausblenden
- Auswahl der Hand: beide Hände, rechts, links, beide + Begleitung, nur Begleitung
- Erkennen: locker (1 Ton), mittel (Hälfte), streng (alle Töne; springt nie von selbst weiter, merkt Töne einer vorauseilenden Hand vor)
- Klick in die Noten springt dorthin; Pfeiltasten, Bild↑/↓, Leertaste; linkes Pedal blättert um

**Vorspielen**
- Spielt ab der Markierung über das E-Piano (MIDI) oder die Lautsprecher des Computers
- Berücksichtigt Dynamik, Gabeln, Akzente, Artikulation, Tempoangaben, ritardando/accelerando, Fermaten und Pedal aus den Noten
- Tempo-Regler (pro Stück gemerkt); alles, beide Hände, eine Hand oder nur die Begleitung vorspielen

**Klaviatur und Fingersätze**
- Klaviatur mit den Tönen an der Markierung, farbig nach Hand, und den gerade gedrückten Tasten
- Gedruckte Fingersätze und automatisch abgeleitete Vorschläge für Töne ohne Fingersatz

**Sonstiges**
- Testtastatur: Computertastatur als Klavier (nach Lage der Tasten, für QWERTZ und QWERTY)
- Oberfläche auf Deutsch und Englisch: Deutsch bei deutschem System, sonst Englisch; umschaltbar in der Hilfe („Deutsch“ / „English“)
- Hilfe zeigt die Versionsnummer und Links zu den Drittanbieter-Lizenzen und zum Log-Ordner
- Kompakte Werkzeugleiste: Bei schmalem Fenster wandern Hand, Erkennen, Blättern, Vorspielen und Klang in ein Einstellungsmenü hinter ⚙
- Vollbild per ⛶-Knopf oder F11
- Optionales Log der Tastendrücke und Entscheidungen des Mitverfolgens zur Fehlersuche
- Funktioniert vollständig offline, sendet keine Daten
