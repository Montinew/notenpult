# Notenpult

**[English](#english) · [Deutsch](#deutsch)**

![Notenpult mit geöffnetem Stück / Notenpult with a score open](docs/img/en/main.png)

---

<a id="english"></a>
## English

Notenpult is a free music stand app for piano players on Windows and macOS. It shows your sheet music, follows along while you play on a digital piano connected by USB, and turns the page for you. It can also play a piece back to you, and it shows a keyboard with fingerings.

### What it does

- **Shows sheet music**: MusicXML files (`.musicxml`, `.mxl`) open directly. MuseScore files (`.mscz`) open if MuseScore is installed on the same computer.
- **Follows your playing**: connect a digital piano by USB-MIDI and just start playing. A blue marker moves along with you, and the page turns when you reach the last visible line.
- **Plays pieces back**: with dynamics, tempo changes, fermatas and pedal, through your digital piano or the computer's speakers. You can play one hand and let Notenpult play the other.
- **Book view and more devices**: two pages side by side, or a tablet next to the computer showing the next page, like an open music book. The second device only needs a browser. Notenpult can also run as a server only: the piano is then connected to a tablet or laptop whose browser follows along.
- **Keyboard with fingerings**: shows the notes at the marker on a keyboard, with the printed fingerings and suggested ones for notes that have none.
- **English and German**: the language follows your system and can be switched in the help.
- **Includes example pieces** in three levels (easy, intermediate, advanced), all public domain with arrangements made for Notenpult.

### Download

**[Download the latest version](../../releases/latest)**

- Windows: `Notenpult-Setup-<version>.exe`
- macOS: `Notenpult-<version>-mac.dmg`

Notenpult is not signed with a paid developer certificate. Windows and macOS will warn you the first time you open it. The [manual](docs/en/MANUAL.md#installation) explains what to click.

### System requirements

- Windows 10 or 11 (64-bit, x64), or macOS 12 Monterey or later (Apple Silicon and Intel)
- Optional: a digital piano or keyboard with USB-MIDI, for following and page turning
- Optional: [MuseScore 4](https://musescore.org/download) (free), only needed to open `.mscz` files

### Quick start

1. Download and install Notenpult (see above).
2. Connect your digital piano by USB and switch it on. The dot at the top right turns green and shows its name.
3. Click **☰ Scores** at the top left and pick a piece, for example from **♪ Examples**. Or drag your own MusicXML or MuseScore file into the window.
4. Start playing. The marker follows you and the page turns by itself. Press **▶** to hear the piece first.

### Documentation

- [User manual (English)](docs/en/MANUAL.md)
- [Changelog](CHANGELOG.md)
- Found a bug? [Report it here](../../issues/new?template=bug_report.md)

### License and cost

Notenpult is written by David Bachmann. © 2026 David Bachmann.

Notenpult is freeware: free of charge for private use and for use in lessons and schools. You may pass on the unmodified installer. Selling it is not allowed. Details: [LICENSE.md](LICENSE.md).

This repository contains only documentation and the installers, not the source code.

Notenpult uses third-party components (OpenSheetMusicDisplay, VexFlow, JSZip, Electron/Chromium) under their own licenses. The full texts are in `THIRD_PARTY_LICENSES.txt`, which is installed with the app; in Notenpult, open the help (**?**) and click **Licenses**.

---

<a id="deutsch"></a>
## Deutsch

Notenpult ist ein kostenloses Notenpult für Klavierspielende, für Windows und macOS. Es zeigt deine Noten an, verfolgt mit, was du auf deinem per USB angeschlossenen E-Piano spielst, und blättert automatisch um. Außerdem kann es Stücke vorspielen und eine Klaviatur mit Fingersätzen einblenden.

### Was Notenpult kann

- **Noten anzeigen**: MusicXML-Dateien (`.musicxml`, `.mxl`) öffnet Notenpult direkt. MuseScore-Dateien (`.mscz`) gehen, wenn MuseScore auf demselben Computer installiert ist.
- **Mitverfolgen und umblättern**: E-Piano per USB-MIDI anschließen und losspielen. Eine blaue Markierung läuft mit, und wenn du die letzte sichtbare Zeile erreichst, wird umgeblättert.
- **Vorspielen**: mit Lautstärke, Tempowechseln, Fermaten und Pedal, über dein E-Piano oder die Lautsprecher des Computers. Du kannst eine Hand selbst spielen und die andere vorspielen lassen.
- **Buchansicht und weitere Geräte**: zwei Seiten nebeneinander, oder ein Tablet neben dem Computer zeigt die Folgeseite, wie ein aufgeschlagenes Notenbuch. Auf dem zweiten Gerät genügt ein Browser. Notenpult kann auch nur als Server laufen: Das Klavier hängt dann an einem Tablet oder Laptop, dessen Browser mitverfolgt.
- **Klaviatur mit Fingersätzen**: zeigt die Töne an der Markierung auf einer Klaviatur, mit den gedruckten Fingersätzen und Vorschlägen für Töne ohne Fingersatz.
- **Deutsch und Englisch**: Die Sprache richtet sich nach deinem System und lässt sich in der Hilfe umschalten.
- **Beispielstücke** in drei Schwierigkeitsstufen (leicht, mittel, fortgeschritten), alle gemeinfrei und eigens für Notenpult gesetzt.

### Herunterladen

**[Neueste Version herunterladen](../../releases/latest)**

- Windows: `Notenpult-Setup-<Version>.exe`
- macOS: `Notenpult-<Version>-mac.dmg`

Notenpult ist nicht mit einem kostenpflichtigen Entwicklerzertifikat signiert. Windows und macOS warnen deshalb beim ersten Öffnen. Was du dann anklicken musst, steht in der [Anleitung](docs/de/ANLEITUNG.md#installation).

### Systemvoraussetzungen

- Windows 10 oder 11 (64 Bit, x64) oder macOS 12 Monterey oder neuer (Apple Silicon und Intel)
- Optional: ein E-Piano oder Keyboard mit USB-MIDI, zum Mitverfolgen und Umblättern
- Optional: [MuseScore 4](https://musescore.org/download) (kostenlos), nur nötig für `.mscz`-Dateien

### Kurzstart

1. Notenpult herunterladen und installieren (siehe oben).
2. E-Piano per USB anschließen und einschalten. Der Punkt oben rechts wird grün und zeigt den Gerätenamen.
3. Oben links auf **☰ Noten** klicken und ein Stück wählen, zum Beispiel aus **♪ Beispiele**. Oder eine eigene MusicXML- oder MuseScore-Datei ins Fenster ziehen.
4. Losspielen. Die Markierung läuft mit, und es wird von selbst umgeblättert. Mit **▶** kannst du dir das Stück vorher anhören.

### Dokumentation

- [Anleitung (Deutsch)](docs/de/ANLEITUNG.md)
- [Änderungen](CHANGELOG.md)
- Fehler gefunden? [Hier melden](../../issues/new?template=bug_report.md)

### Lizenz und Kosten

Notenpult ist von David Bachmann. © 2026 David Bachmann.

Notenpult ist Freeware: kostenlos für die private Nutzung und für den Einsatz in Unterricht und Schule. Den unveränderten Installer darfst du weitergeben, verkaufen darfst du ihn nicht. Einzelheiten: [LICENSE.md](LICENSE.md).

Dieses Repository enthält nur die Dokumentation und die Installer, keinen Quellcode.

Notenpult enthält Komponenten von Drittanbietern (OpenSheetMusicDisplay, VexFlow, JSZip, Electron/Chromium), die unter ihren eigenen Lizenzen stehen. Die vollständigen Texte stehen in `THIRD_PARTY_LICENSES.txt`, die mit der App installiert wird; in Notenpult über die Hilfe (**?**) → **Lizenzen**.
