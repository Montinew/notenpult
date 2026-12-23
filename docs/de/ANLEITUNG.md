# Notenpult – Anleitung

*[English version](../en/MANUAL.md)*

Notenpult zeigt deine Klaviernoten am Computer an, hört über ein angeschlossenes E-Piano mit, was du spielst, und blättert automatisch um. Es kann Stücke vorspielen und zeigt auf Wunsch eine Klaviatur mit Fingersätzen.

## Inhalt

1. [Installation](#installation)
2. [Sprache](#sprache)
3. [E-Piano anschließen](#e-piano-anschließen)
4. [Das Fenster im Überblick](#das-fenster-im-überblick)
5. [Noten hinzufügen](#noten-hinzufügen)
6. [Bibliothek und Kategorien](#bibliothek-und-kategorien)
7. [Mitverfolgen und Umblättern](#mitverfolgen-und-umblättern)
8. [Zwei Geräte](#zwei-geräte)
9. [Vorspielen](#vorspielen)
10. [Klaviatur und Fingersätze](#klaviatur-und-fingersätze)
11. [Testtastatur (ohne E-Piano)](#testtastatur-ohne-e-piano)
12. [Tastenkürzel](#tastenkürzel)
13. [Fehlerbehebung](#fehlerbehebung)
14. [Deinstallation](#deinstallation)
15. [Datenschutz](#datenschutz)

---

## Installation

Die Installationsdateien findest du auf der Seite [Releases](../../../../releases/latest) unter „Assets“.

### Windows

1. Lade `Notenpult-Setup-<Version>.exe` herunter und starte die Datei.
2. Windows zeigt wahrscheinlich die blaue Meldung **„Der Computer wurde durch Windows geschützt“**. Das liegt daran, dass Notenpult nicht mit einem kostenpflichtigen Zertifikat signiert ist. Klicke auf **„Weitere Informationen“** und dann auf **„Trotzdem ausführen“**.
3. Folge dem Installationsassistenten. Du kannst den Installationsordner selbst wählen. Administratorrechte sind nicht nötig, Notenpult wird nur für dein Benutzerkonto installiert.
4. Danach findest du Notenpult im Startmenü und als Verknüpfung auf dem Desktop.

Bei der Installation wird Notenpult für die Dateitypen `.mscz`, `.mxl` und `.musicxml` angemeldet. Mit einem Doppelklick auf eine solche Datei kannst du sie in Notenpult öffnen (über „Öffnen mit“, falls schon ein anderes Programm zuständig ist).

### macOS

1. Lade `Notenpult-<Version>-mac.dmg` herunter und öffne die Datei per Doppelklick.
2. Ziehe **Notenpult** in den Ordner **Programme**.
3. Beim ersten Start blockiert macOS die App, weil sie nicht von Apple beglaubigt ist. So öffnest du sie trotzdem:
   - **macOS 12 bis 14:** Im Finder unter „Programme“ mit der rechten Maustaste (oder Ctrl-Klick) auf **Notenpult** klicken, **„Öffnen“** wählen und in der Rückfrage noch einmal **„Öffnen“** klicken.
   - **macOS 15 und neuer:** Notenpult einmal normal starten und die Meldung schließen. Dann **Systemeinstellungen → Datenschutz & Sicherheit** öffnen, nach unten scrollen und bei Notenpult auf **„Dennoch öffnen“** klicken. Mit deinem Passwort bestätigen.
4. Ab dann startet Notenpult normal.

Meldet macOS stattdessen, die App sei **„beschädigt und kann nicht geöffnet werden“**, hilft dieser Befehl im Programm **Terminal** (danach Notenpult neu starten):

```
xattr -dr com.apple.quarantine /Applications/Notenpult.app
```

Der Befehl entfernt nur die Download-Markierung, die macOS an heruntergeladene Dateien hängt.

---

## Sprache

Notenpult gibt es auf Deutsch und Englisch. Ist dein System auf Deutsch eingestellt, startet Notenpult auf Deutsch, sonst auf Englisch. Zum Umschalten öffnest du die Hilfe (**?** oben rechts) und klickst oben rechts in der Hilfe auf **Deutsch** oder **English**. Notenpult merkt sich deine Wahl.

Unten in der Hilfe stehen die Versionsnummer und zwei Links:

- **Lizenzen** öffnet die Lizenztexte der Drittanbieter-Komponenten (`THIRD_PARTY_LICENSES.txt`).
- **Log-Ordner** öffnet den Ordner mit den Log-Dateien (siehe [Fehler melden](#fehler-melden-das-log)).

In dieser Anleitung stehen die deutschen Bezeichnungen. Die englischen findest du im [englischen Handbuch](../en/MANUAL.md).

---

## E-Piano anschließen

Zum Mitverfolgen braucht Notenpult ein E-Piano oder Keyboard mit **USB-MIDI**. Die meisten neueren Digitalpianos haben dafür einen USB-Anschluss vom Typ B („USB to Host“), wie bei einem Drucker.

1. Verbinde das E-Piano mit einem USB-Kabel mit dem Computer und schalte es ein.
2. Rechts oben in Notenpult wird der Punkt **grün** und zeigt den Namen des Geräts. Steht dort „kein MIDI-Gerät“, ist noch nichts verbunden.

Du kannst das Piano auch bei laufendem Notenpult anschließen oder ausschalten. Notenpult meldet kurz „… verbunden“ bzw. „… getrennt“.

Manche Pianos brauchen unter Windows einen Treiber des Herstellers (zum Beispiel Yamaha „Steinberg USB Driver“). Die meisten funktionieren ohne. Bluetooth-MIDI wird nicht offiziell unterstützt.

Ohne E-Piano kannst du Notenpult trotzdem verwenden: zum Anzeigen, Vorspielen über die Lautsprecher und mit der [Testtastatur](#testtastatur-ohne-e-piano).

---

## Das Fenster im Überblick

![Hauptfenster](../img/main.png)

In der Leiste oben, von links nach rechts:

| Element | Bedeutung |
|---|---|
| **☰ Noten** | öffnet die Bibliothek mit allen Stücken |
| Titel, Takt | das geöffnete Stück und der aktuelle Takt |
| **Hand** | welche Hand (oder Stimme) du selbst spielst |
| **Erkennen** | wie genau ein Akkord getroffen sein muss: locker, mittel, streng |
| **Blättern** | Halbseite, bei der letzten oder bei der vorletzten Zeile umblättern |
| **Fingersatz** | gedruckte Fingersätze anzeigen oder ausblenden |
| **Ansicht** | hell (schwarze Noten auf Creme) oder dunkel (cremefarbene Noten auf Schwarz) |
| **Folgen** | Mitverfolgen ein/aus |
| **▶**, Tempo-Regler, **Vorspielen**, **Klang** | Wiedergabe starten/stoppen, Grundtempo, was erklingt, wo es erklingt |
| **−** / **+** | Noten kleiner / größer |
| **🎹** | Klaviatur mit Fingersätzen |
| **⌨** | Testtastatur (Computertastatur als Klavier) |
| **📡** | Weitere Geräte: ein Tablet oder zweiter Computer zeigt die Folgeseite; auf Wunsch ist ein Browser das Hauptgerät |
| **📖** | Buchansicht: zwei Seiten nebeneinander (auch <kbd>B</kbd>) |
| **⛶** | Vollbild (auch <kbd>F11</kbd>) |
| **⚙** | Einstellungsmenü (nur bei schmalem Fenster, siehe unten) |
| **?** | Hilfe, Sprachumschaltung, Version, Lizenzen, Log-Ordner |
| Punkt mit Name | MIDI-Status: grün = E-Piano verbunden, „kein MIDI-Gerät“ = nichts verbunden |

Unten in der Fußzeile siehst du unter **Gespielt:** die zuletzt gespielten Töne, rechts eine Statuszeile (zum Beispiel Tempo, Lautstärke und Pedal während des Vorspielens) und das Häkchen **Log** für die Fehlersuche.

**Schmales Fenster:** Ist das Fenster zu schmal für die ganze Werkzeugleiste, wandern die Einstellungen **Hand**, **Erkennen**, **Blättern**, **Fingersatz**, **Ansicht**, **Vorspielen** und **Klang** in ein Menü hinter dem Knopf **⚙** (Tooltip „Einstellungen“). Ein Klick auf **⚙** öffnet es. Im breiten Fenster oder im Vollbild stehen sie wieder direkt in der Leiste.

---

## Noten hinzufügen

Notenpult liest zwei Arten von Notendateien:

- **MusicXML** (`.musicxml`, `.mxl`, auch `.xml`): das Austauschformat, das fast alle Notenprogramme exportieren. Funktioniert immer.
- **MuseScore** (`.mscz`): funktioniert, wenn [MuseScore](https://musescore.org/download) (kostenlos) auf demselben Computer installiert ist. Notenpult benutzt MuseScore im Hintergrund, um die Datei einzulesen. Beim ersten Öffnen eines Stücks dauert das ein paar Sekunden.

### Dateien in die Bibliothek aufnehmen

- **Ziehen und ablegen:** Zieh eine oder mehrere Dateien aus dem Explorer bzw. Finder ins Notenpult-Fenster.
- **Datei …:** Klicke auf **☰ Noten** und dann auf **Datei …** und wähle die Dateien aus.

In beiden Fällen kopiert Notenpult die Dateien in deinen [Notenordner](#der-notenordner) und öffnet das erste Stück gleich. Das Original bleibt, wo es war.

Öffnest du eine Notendatei per **Doppelklick** im Explorer oder Finder, zeigt Notenpult sie nur an, ohne sie zu kopieren. Soll sie dauerhaft in die Bibliothek, zieh sie ins Fenster.

### Noten aus anderen Programmen

Exportiere das Stück im Notenprogramm als MusicXML:

| Programm | Menü |
|---|---|
| MuseScore | `.mscz` direkt verwenden, oder Datei → Exportieren → MusicXML |
| Sibelius | Datei → Exportieren → MusicXML |
| Finale | Datei → Exportieren → MusicXML |
| Dorico | Datei → Exportieren → MusicXML |

Die genauen Menünamen können je nach Programmversion abweichen.

### Woher bekomme ich Noten?

Freie Noten im MusicXML- oder MuseScore-Format gibt es zum Beispiel hier:

- [IMSLP](https://imslp.org) – vor allem klassische, gemeinfreie Werke (oft nur als PDF, manchmal auch MusicXML)
- [Mutopia Project](https://www.mutopiaproject.org) – freie Ausgaben klassischer Musik
- [MuseScore.com](https://musescore.com) – viele Bearbeitungen von Nutzerinnen und Nutzern im `.mscz`-Format

Bitte achte auf die Rechte: Nicht alles, was im Netz steht, ist frei. Gemeinfrei sind in der Regel Werke von Komponistinnen und Komponisten, die vor mehr als 70 Jahren gestorben sind; eine neue Ausgabe oder Bearbeitung kann trotzdem geschützt sein. Die Lizenz steht meist auf der jeweiligen Seite.

PDF-Dateien und Fotos von Noten kann Notenpult nicht lesen. Dafür bräuchte es zuerst eine Notenerkennung (zum Beispiel die PDF-Importfunktion von MuseScore), deren Ergebnis du als MusicXML speicherst.

---

## Bibliothek und Kategorien

![Bibliothek](../img/library.png)

Ein Klick auf **☰ Noten** (oder die Taste <kbd>N</kbd>) öffnet die Bibliothek.

- **Suchen …**: Tippe einen Teil des Titels oder Ordnernamens. Mit <kbd>Enter</kbd> öffnest du den ersten Treffer.
- **Ordner** klappen per Klick auf und zu. Notenpult merkt sich, welche offen sind. Die Zahl rechts zeigt, wie viele Stücke darin liegen.
- Ein Klick auf ein Stück öffnet es. Beim nächsten Start öffnet Notenpult das zuletzt gespielte Stück wieder.

### ♪ Beispiele

Unter **♪ Beispiele (mitgeliefert)** liegen Stücke zum Ausprobieren in drei Stufen: **Leicht**, **Mittel** und **Fortgeschritten**. Es sind gemeinfreie Melodien und Klavierwerke; die Klaviersätze wurden eigens für Notenpult geschrieben und stehen unter CC0 (frei verwendbar). Die Beispiele lassen sich nicht ändern oder löschen.

### Der Notenordner

Deine eigenen Stücke liegen in einem normalen Ordner auf deinem Computer:

- Standard: **Dokumente\Notenpult** (Windows) bzw. **Dokumente/Notenpult** (macOS).
- Unten in der Bibliothek steht, welcher Ordner gerade benutzt wird („Notenordner: …“). Mit **ändern** daneben wählst du einen anderen, zum Beispiel einen Ordner in deiner Cloud-Ablage.
- Der Knopf **Ordner** öffnet den Notenordner im Explorer bzw. Finder.

### Kategorien

**Unterordner im Notenordner werden in der Bibliothek zu Kategorien.** Leg zum Beispiel die Ordner „Klassik“, „Pop“ und „Unterricht“ an und verschiebe die Dateien dort hinein. Unterordner in Unterordnern gehen auch.

- Neu importierte Dateien landen immer in der obersten Ebene. Einsortieren kannst du sie anschließend im Explorer bzw. Finder.
- Ein Ordner, der genau ein Stück enthält, wird als einzelner Eintrag mit dem Ordnernamen angezeigt.
- Unterstriche im Dateinamen werden als Leerzeichen angezeigt.
- Liegen mehrere Fassungen mit gleichem Namen nebeneinander (etwa `Stück.mscz` und `Stück.musicxml`), zeigt Notenpult nur eine davon an.
- Ordner, deren Name mit einem Punkt beginnt, werden nicht angezeigt.

### Stücke in MuseScore weiterbearbeiten

Du kannst eine `.mscz`-Datei im Notenordner jederzeit in MuseScore öffnen und ändern. Nach dem Speichern öffne die Bibliothek in Notenpult neu und wähle das Stück noch einmal; Notenpult liest es dann neu ein.

### MuseScore

Unten in der Bibliothek steht, ob MuseScore gefunden wurde. Notenpult sucht es an den üblichen Installationsorten (MuseScore 4 und MuseScore Studio, auch MuseScore 3).

- **„MuseScore: gefunden“**: alles bereit. Mit **anderes wählen** verwendest du eine andere MuseScore-Installation.
- **MuseScore nicht gefunden:** `.mscz`-Dateien erscheinen dann nicht in der Liste. Mit **Herunterladen** kommst du zur MuseScore-Downloadseite. Ist MuseScore an einem ungewöhnlichen Ort installiert, zeig Notenpult mit **Programm suchen …** den Weg (Windows: `MuseScore4.exe`, macOS: die MuseScore-App).

---

## Mitverfolgen und Umblättern

1. Öffne ein Stück.
2. Spiel einfach los. Die **blaue Markierung** wartet auf die Töne an ihrer Stelle und rückt weiter, sobald du sie gespielt hast.
3. Erreichst du die letzte sichtbare Zeile, wird umgeblättert: Die aktuelle Zeile springt nach oben.

**Neu anfangen:** Klicke in die Noten; die Markierung springt an diesen Takt. Mit <kbd>Pos1</kbd> geht es zum Anfang, mit <kbd>→</kbd> / <kbd>←</kbd> einen Schritt vor oder zurück.

**Falsche Töne** werden ignoriert. Die Markierung wartet, bis der richtige Ton kommt (bei „streng“), oder springt zu den nächsten passenden Tönen (bei „locker“ und „mittel“).

### Einstellungen

Die Einstellungen stehen oben in der Leiste. Bei schmalem Fenster findest du **Hand**, **Erkennen**, **Blättern**, **Fingersatz**, **Ansicht**, **Vorspielen** und **Klang** stattdessen im Menü hinter **⚙**.

**Hand** – was du selbst spielst. Die Markierung wartet nur auf diese Töne:

- „beide Hände“, „rechts“, „links“
- „beide + Begleitung“ und „nur Begleitung“: für Stücke mit einer zweiten Stimme, zum Beispiel einem Begleitpart beim vierhändigen Spiel oder einem Gesangs- oder Instrumentalpart über dem Klaviersystem

Was es im Stück nicht gibt, ist ausgegraut.

**Erkennen** – wie viele Töne eines Akkords oder Schlags gespielt sein müssen, bevor es weitergeht:

- **locker (1 Ton):** ein Ton genügt. Gut für Anfang und Übung; ausgelassene Töne werden übersprungen.
- **mittel (Hälfte):** die Hälfte der Töne genügt.
- **streng (alle):** Die Markierung wartet immer, bis alle Töne an ihrer Stelle gespielt sind, und springt nie von selbst weiter. Spielt eine Hand voraus, merkt sich Notenpult deren Töne schon vor. Ein wiederholter Anschlag desselben Tons zählt nicht doppelt.

**Blättern** – drei Möglichkeiten:
- **Halbseite** (Standard): Erreichst du die letzte sichtbare Zeile, bleibt sie stehen. Oben, über den Zeilen, die du schon gespielt hast, erscheinen die folgenden Zeilen, abgetrennt durch eine blaue Linie. So kannst du vorauslesen, ohne dass etwas springt. Kommt die Markierung oben an, rückt die Seite unmerklich nach. Passt über der aktuellen Zeile keine ganze Zeile, blättert Notenpult wie bei „bei letzter Zeile“. Ein Klick auf die eingeblendeten Zeilen blendet sie aus.
- **bei letzter Zeile**: Sobald du die letzte sichtbare Zeile anfängst, rückt sie nach oben.
- **bei vorletzter Zeile**: dasselbe eine Zeile früher. Der Unterschied zeigt sich erst, wenn mindestens drei Notenzeilen auf den Bildschirm passen.

**Fingersatz** – gedruckte Fingersätze in den Noten anzeigen oder ausblenden. Die Klaviatur (🎹) zeigt die Finger weiterhin.

**Ansicht** – *hell*: schwarze Noten auf zartem Creme statt grellem Weiß. *dunkel*: cremefarbene Noten auf Schwarz, angenehm in dunklen Räumen. Mit weiteren Geräten (📡) wählst du die Ansicht am Hauptgerät, alle Folgeseiten übernehmen sie; die Bildseite für E-Reader bleibt schwarz-weiß bzw. weiß auf schwarz. Der Dunkelmodus des Tablets oder Browsers verändert die Noten nicht mehr.

**Folgen** – ausgeschaltet bleibt die Markierung stehen, und du blätterst von Hand.

Notenpult merkt sich diese Einstellungen.

### Von Hand blättern

- <kbd>Bild↓</kbd> / <kbd>Leertaste</kbd>: eine Seite weiter, <kbd>Bild↑</kbd>: zurück
- **Linkes Pedal** (Soft/Una corda) am E-Piano: eine Seite weiter, sofern dein Piano dieses Pedal per MIDI sendet
- **−** / **+** ändert die Notengröße; damit bestimmst du, wie viele Zeilen auf den Bildschirm passen

### Buchansicht

Mit **📖** (oder <kbd>B</kbd>) zeigt Notenpult zwei Seiten nebeneinander, wie ein aufgeschlagenes Notenheft. Das lohnt sich auf breiten Bildschirmen und im Vollbild.

- Die Seite mit der Markierung bleibt stehen, daneben liegt immer schon die folgende Seite.
- Fängst du die rechte Seite an, wechselt die linke auf die übernächste Seite. Du kannst also jederzeit vorauslesen, und die Seite, die du gerade spielst, springt nie.
- Ein Klick auf die Nachbarseite setzt die Markierung an ihren Anfang. <kbd>Bild↓</kbd>/<kbd>Bild↑</kbd>, Leertaste, Mausrad und linkes Pedal blättern seitenweise.
- Die Einstellung **Blättern** gilt in der Buchansicht nicht. **−** / **+** bestimmt, wie viele Zeilen auf eine Seite passen.

---

## Zwei Geräte

Statt zwei Seiten auf einen Bildschirm zu quetschen, kannst du ein zweites Gerät danebenstellen: ein Tablet, ein iPad oder einen zweiten Laptop. Zusammen bilden beide ein aufgeschlagenes Notenbuch. Auf dem zweiten Gerät musst du nichts installieren, ein Webbrowser genügt.

So richtest du es ein:

1. Beide Geräte müssen im **selben WLAN** sein.
2. In Notenpult auf **📡** klicken und **Weitere Geräte erlauben** einschalten.
3. Beim ersten Mal fragt die Firewall, ob Notenpult im Netzwerk erreichbar sein darf. Erlaube es für **private Netzwerke**. Auf dem Mac kommt die Frage, ob Notenpult eingehende Verbindungen annehmen darf: **Erlauben**.
4. Auf dem zweiten Gerät die Kamera auf den QR-Code richten oder die angezeigte Adresse im Browser öffnen.
5. Wähle in Notenpult, ob dieser Computer die **linke** oder die **rechte** Seite zeigt. Das andere Gerät zeigt automatisch die andere.

So funktioniert es:

- Das E-Piano bleibt am Computer mit Notenpult. Dort wird mitverfolgt, vorgespielt und eingestellt.
- Wie in der Buchansicht bleibt die Seite mit der Markierung stehen, und auf dem anderen Gerät liegt schon die folgende. Die Markierung läuft über beide Geräte.
- Ein Tipp in die Noten auf dem zweiten Gerät setzt die Markierung dorthin. Über **☰ Noten** kannst du auch dort ein Stück öffnen, es öffnet sich dann auf beiden Geräten.
- Beide Geräte verwenden dieselben Zeilenumbrüche. Auf einem schmaleren Gerät erscheinen die Noten deshalb kleiner. Mit **−** / **+** am Computer stellst du die Größe für beide ein.
- Jedes Gerät nutzt seine volle Bildschirmhöhe. Am besten schaltest du auf beiden das Vollbild ein (**⛶**).
- Den Bildschirm des Computers hält Notenpult wach, solange ein Stück offen ist. Das zweite Gerät hält Notenpult nur über eine **sichere Verbindung (HTTPS)** wach – so verlangen es die Browser. Dafür richtest du das Gerät einmal ein (siehe unten). Ohne diese Einrichtung stellst du auf iPhone und iPad unter Einstellungen → Anzeige & Helligkeit → Automatische Sperre eine längere Zeit ein.

**Sichere Verbindung einrichten (damit das zweite Gerät wach bleibt):**

1. In Notenpult unter **📡** auf **„iPhone/iPad soll wach bleiben? Sichere Verbindung (HTTPS)“** tippen.
2. Den kleineren QR-Code mit dem iPhone oder iPad scannen und die Seite in **Safari** öffnen. In Chrome lässt sich das Zertifikat auf dem iPhone nicht installieren.
3. Den Schritten auf der Seite folgen: Zertifikat laden, in den Einstellungen installieren, unter Allgemein → Info → Zertifikatsvertrauenseinstellungen einschalten und dann **Sicher verbinden**.
4. Danach genügt der normale QR-Code: Das Gerät wechselt von selbst zur sicheren Adresse (Port 8767).
5. Safari erlaubt das Wachhalten nur nach einem Tipp. Tippe deshalb unten auf **☀ Bildschirm anlassen**. Der Knopf verschwindet, sobald es klappt. Er erscheint wieder, wenn Safari zwischendurch im Hintergrund war.

Das Zertifikat erzeugt Notenpult selbst auf deinem Computer. Es taugt nur für Adressen im Heimnetz (192.168.…, 10.…, 172.16–31.…, *.local), nicht für Websites im Internet. Entfernen kannst du es jederzeit unter Einstellungen → Allgemein → VPN und Geräteverwaltung. Auf Android geht es genauso; die Einrichtungsseite nennt dort die passenden Menüpunkte.
- Ohne den Code in der Adresse kommt niemand an deine Noten. Unter **📡 → Neuen Code erzeugen** machst du alte Adressen ungültig. Wenn du die Funktion nicht brauchst, schalte **Weitere Geräte erlauben** wieder aus.

**E-Reader und ältere Geräte:** Ist der Browser zu alt für Notenpult, zum Beispiel auf einem E-Book-Reader wie dem tolino, öffnet sich automatisch eine einfache Bildseite. Dort zeigt Notenpult die Folgeseite als Bild, ohne Markierung, und aktualisiert es von selbst, wenn umgeblättert wird. Ein Tipp auf die rechte Bildhälfte blättert weiter, auf die linke zurück. Du kannst die einfache Seite auch direkt aufrufen: Ersetze in der Adresse `/?k=` durch `/bild?k=`. Stell am E-Reader eine lange Zeit bis zum Ruhezustand ein, sonst schläft er beim Spielen ein.

### Drei Geräte: Notenpult nur als Server

Der Computer mit Notenpult muss nicht am Klavier stehen. Im Betrieb **Nur Server** liefert er nur die Noten, und zwei Browser bilden das Notenbuch: das **Hauptgerät** mit dem Klavier und die **Folgeseite**. Welches Betriebssystem die Geräte haben, spielt keine Rolle, solange der Browser alles kann.

1. In Notenpult unter **📡** bei **Betrieb** „Nur Server – Hauptgerät ist ein Browser (drei Geräte)“ wählen. Das Fenster zeigt jetzt zwei QR-Codes und die verbundenen Geräte. Der Computer geht in diesem Betrieb nicht in den Ruhezustand.
2. Das E-Piano per USB an das Gerät anschließen, das Hauptgerät werden soll (Tablet, Laptop). Dort den Code **Hauptgerät** scannen.
3. Auf dem zweiten Gerät den Code **Folgeseite** scannen.

Das Hauptgerät braucht einen Browser mit **Web-MIDI**: Chrome oder Edge auf Android, Windows, macOS oder Linux. Web-MIDI gibt es nur über die **sichere Verbindung**. Richte sie deshalb auf dem Hauptgerät zuerst ein (siehe oben). Beim ersten Öffnen fragt Chrome, ob die Seite MIDI-Geräte verwenden darf: erlauben. Wurde die Frage abgelehnt oder weggetippt, links in der Adressleiste auf das Symbol tippen → Berechtigungen → **MIDI-Geräte** → Zulassen, dann die Seite neu laden. Safari auf iPhone und iPad kann kein MIDI. Auf dem iPad geht es mit einer Browser-App, die Web-MIDI nachrüstet (zum Beispiel „Web MIDI Browser“).

Auf dem Hauptgerät gibt es alles wie in der App: Mitverfolgen, Vorspielen über das E-Piano, Tempo, Klaviatur und die Bibliothek des Computers. Ein Gerät kann unter **📡** auch nachträglich zum Hauptgerät werden („Dieses Gerät als Hauptgerät“). Das bisherige zeigt dann die Folgeseite. Um wieder selbst am Computer zu spielen, stellst du unter **📡 → Betrieb** zurück auf „Dieser Computer ist das Hauptgerät“.

---

## Vorspielen

![Vorspielen](../img/playback.png)

- **▶** (oder <kbd>P</kbd>) spielt ab der Markierung. Die Markierung läuft mit, und es wird umgeblättert. **■** stoppt.
- Ein Klick in die Noten während der Wiedergabe springt dorthin.
- Der **Tempo-Regler** stellt das Grundtempo in Vierteln pro Minute ein (30 bis 200). Anfangs gilt das Tempo aus den Noten. Notenpult merkt sich deine Einstellung für jedes Stück.
- Die Auswahl **Vorspielen** daneben legt fest, was erklingt: „alles“, „beide Hände“, „nur rechts“, „nur links“ oder „nur Begleitung“. So kannst du zum Beispiel die linke Hand vorspielen lassen und die rechte selbst dazuspielen.
- Die Auswahl **Klang** legt fest, wo es erklingt: **🎹** mit dem Namen deines E-Pianos (über USB-MIDI, klingt am besten) oder **💻 Laptop-Lautsprecher** (ein einfacher eingebauter Klang).
- Bei schmalem Fenster stehen beide Auswahllisten im Menü **⚙**.

Notenpult spielt mit Vortrag, so wie es in den Noten steht: Lautstärke (pp bis ff, sf, fp), Crescendo und Diminuendo (Gabeln und „cresc.“/„dim.“), Akzente, Staccato, Tenuto und Bindebögen, Tempowechsel, ritardando, accelerando und „a tempo“, Fermaten sowie das Pedal. Das Pedal geht beim E-Piano an das Haltepedal.

Während der Wiedergabe steht unten rechts, was gerade gilt, zum Beispiel „♩ = 72 · rit. · mf · cresc. · Pedal“.

Während der Wiedergabe wertet Notenpult deine eigenen Töne nicht für das Mitverfolgen aus.

Wie gut das Vorspielen klingt, hängt von der Notendatei ab: Fehlen dort Dynamik und Tempoangaben, spielt Notenpult gleichmäßig in mittlerer Lautstärke.

---

## Klaviatur und Fingersätze

![Klaviatur mit Fingersätzen](../img/keyboard.png)

**🎹** (oder <kbd>K</kbd>) blendet unten eine Klaviatur ein. Sie zeigt die Töne an der Markierung, auch noch gehaltene Töne (blass):

- **blau** = rechte Hand
- **orange** = linke Hand
- **grau** = Begleitung
- **grün** = was du gerade am Piano drückst

Die **Zahl auf der Taste** ist der Finger (1 = Daumen bis 5 = kleiner Finger):

- **gefüllter Kreis:** im Notentext gedruckter Fingersatz
- **gestrichelter Kreis:** von Notenpult aus der Handlage abgeleitet

Die abgeleiteten Fingersätze berücksichtigen Handspanne, Daumenuntersatz, Lagenwechsel und die gedruckten Fingersätze. Sie sind ein Vorschlag und ersetzen nicht den Rat deiner Klavierlehrerin oder deines Klavierlehrers.

---

## Testtastatur (ohne E-Piano)

Mit **⌨** (oder <kbd>T</kbd>) wird die Computertastatur zum Klavier. So kannst du Notenpult ohne E-Piano ausprobieren. Die Töne erklingen über die gewählte Klangausgabe und zählen für das Mitverfolgen.

Auf einer deutschen Tastatur (QWERTZ):

| Taste | A | W | S | E | D | F | T | G | Z | H | U | J | K | O | L | P | Ö |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ton | C | C♯ | D | D♯ | E | F | F♯ | G | G♯ | A | B | H | C | C♯ | D | D♯ | E |

- Die mittlere Buchstabenreihe (A bis K) sind die weißen Tasten, die Reihe darüber die schwarzen, wie auf dem Klavier.
- <kbd>Y</kbd> / <kbd>X</kbd> (unten links): eine Oktave tiefer / höher. Anfangs beginnt die Reihe beim eingestrichenen C (C4).
- Notenpult richtet sich nach der Lage der Tasten, nicht nach ihrer Beschriftung. Auf einer englischen Tastatur (QWERTY) sind es also genau dieselben Tasten, sie heißen nur anders: Gis ist dort die Taste „Y“, eine Oktave tiefer die Taste „Z“.
- Solange die Testtastatur an ist, gelten die Buchstaben als Klaviertasten; die Buchstaben-Kürzel (N, F, K, P …) funktionieren dann nicht. Zum Ausschalten auf **⌨** klicken.

---

## Tastenkürzel

| Taste | Funktion |
|---|---|
| <kbd>N</kbd> | Bibliothek öffnen/schließen |
| <kbd>F</kbd> | Mitverfolgen ein/aus |
| <kbd>P</kbd> | Vorspielen / Stopp |
| <kbd>K</kbd> | Klaviatur ein/aus |
| <kbd>T</kbd> | Testtastatur ein |
| <kbd>B</kbd> | Buchansicht ein/aus |
| <kbd>→</kbd> / <kbd>←</kbd> | Markierung einen Schritt vor/zurück |
| <kbd>Pos1</kbd> | zum Anfang |
| <kbd>Bild↓</kbd> / <kbd>Leertaste</kbd> | eine Seite weiter |
| <kbd>Bild↑</kbd> | eine Seite zurück |
| <kbd>+</kbd> / <kbd>−</kbd> | Noten größer/kleiner |
| <kbd>?</kbd> | Hilfe |
| <kbd>F11</kbd> | Vollbild ein/aus |
| <kbd>Esc</kbd> | Hilfe bzw. Bibliothek schließen, Vollbild verlassen |
| Klick in die Noten | Markierung an diese Stelle |
| linkes Pedal am E-Piano | eine Seite weiter |

---

## Fehlerbehebung

### Das zweite Gerät verbindet sich nicht

- Sind beide Geräte im selben WLAN? Gäste-WLANs trennen die Geräte oft voneinander.
- Die Firewall muss Notenpult erlauben. Unter Windows: Einstellungen → Datenschutz und Sicherheit → Windows-Sicherheit → Firewall- und Netzwerkschutz → „Zugriff von App durch Firewall zulassen“ → Notenpult für **Privat** anhaken.
- Zeigt Notenpult mehrere Adressen (zum Beispiel wegen VPN), probiere die anderen aus.
- „Port 8766 ist schon belegt“: Läuft Notenpult zweimal? Dann das andere Fenster schließen. Die sichere Verbindung nutzt zusätzlich Port 8767.

### Der Punkt oben rechts bleibt grau / „kein MIDI-Gerät“

- Ist das Piano eingeschaltet und mit dem **USB-Anschluss** (nicht mit einem Kopfhörer- oder Audioausgang) verbunden?
- Ein anderes USB-Kabel oder einen anderen USB-Anschluss am Computer versuchen. Manche Kabel laden nur und übertragen keine Daten.
- Andere Programme schließen, die das Piano benutzen könnten (zum Beispiel Hersteller-Apps). Unter Windows kann ein MIDI-Gerät oft nur von einem Programm gleichzeitig benutzt werden.
- Unter Windows: Braucht dein Piano einen Treiber des Herstellers? Hinweise stehen in der Anleitung des Pianos.
- Notenpult neu starten, nachdem das Piano angeschlossen und eingeschaltet ist.

### Beim Vorspielen kommt nichts aus dem E-Piano

- Prüfe in der Auswahl **Klang** neben dem Tempo-Regler (oder im Menü **⚙**), ob **🎹** mit dem Namen deines Pianos gewählt ist.
- Ist am Piano die Lautstärke aufgedreht?
- Zum Test auf **💻 Laptop-Lautsprecher** umschalten.

### .mscz-Dateien erscheinen nicht in der Bibliothek

- Unten in der Bibliothek steht dann „MuseScore nicht gefunden“. Installiere [MuseScore](https://musescore.org/download) oder zeig Notenpult mit **Programm suchen …**, wo es liegt.
- Alternativ in MuseScore das Stück über Datei → Exportieren als MusicXML speichern und diese Datei verwenden.
- Das erste Öffnen einer `.mscz`-Datei dauert etwas, weil MuseScore sie im Hintergrund umwandelt.

### Die Markierung bleibt hängen

- Steht **Erkennen** auf „streng“, wartet die Markierung, bis wirklich alle Töne an ihrer Stelle gespielt sind. Stell auf **„locker“** oder **„mittel“**, dann geht es auch weiter, wenn ein Ton fehlt.
- Prüfe die Einstellung **Hand**: Steht dort „beide Hände“, wartet die Markierung auch auf die linke Hand.
- Klicke an die Stelle in den Noten, an der du weiterspielen willst, oder drücke <kbd>→</kbd>.
- Verzierungen, Vorschläge und sehr dichte Läufe können das Mitverfolgen durcheinanderbringen. Hier hilft „locker“.

### Es wird zu früh oder zu spät umgeblättert

- **Blättern** auf „Halbseite“ stellen (Standard): Dann siehst du schon in der letzten Zeile, wie es weitergeht.
- Mit **−** / **+** die Notengröße ändern, damit mehr oder weniger Zeilen auf den Bildschirm passen.

### Ein Stück sieht falsch aus oder lässt sich nicht öffnen

Notenpult stellt die Noten selbst dar, nicht MuseScore. Einzelne Zeichen können deshalb anders aussehen oder fehlen. Lässt sich eine Datei gar nicht öffnen, exportiere sie im Notenprogramm neu als MusicXML.

### Fehler melden: das Log

Wenn sich Notenpult beim Mitverfolgen seltsam verhält, hilft ein Protokoll bei der Fehlersuche:

1. Unten links das Häkchen **Log** setzen.
2. Die Stelle spielen, an der der Fehler auftritt.
3. Das Häkchen wieder entfernen.

Notenpult schreibt dabei jeden Tastendruck, jedes Pedal und jede Entscheidung des Mitverfolgens in eine Textdatei (eine Datei pro Tag, `notenpult-JJJJ-MM-TT.log`).

Zum Finden der Datei öffnest du die Hilfe (**?**) und klickst unten auf **Log-Ordner**. Der Ordner öffnet sich im Explorer bzw. Finder. Zur Information, er liegt hier:

- Windows: `%APPDATA%\Notenpult\logs`
- macOS: `~/Library/Application Support/Notenpult/logs`

Hänge diese Datei an deine [Fehlermeldung](../../../../issues/new?template=bug_report.md) an. Das Log enthält nur Notenpult-Daten (gespielte Töne, Takte, Einstellungen, Stückname), keine anderen Daten von deinem Computer.

---

## Deinstallation

### Windows

**Einstellungen → Apps → Installierte Apps** (Windows 10: Apps & Features), **Notenpult** suchen und **Deinstallieren** wählen.

### macOS

**Notenpult** aus dem Ordner „Programme“ in den Papierkorb ziehen.

### Was übrig bleibt

- **Dein Notenordner** (Standard: Dokumente/Notenpult) bleibt erhalten, damit deine Noten nicht verloren gehen. Lösch ihn selbst, wenn du ihn nicht mehr brauchst.
- **Einstellungen, Zwischenspeicher und Logs** liegen im App-Datenordner. Wenn du alles entfernen willst, lösche diesen Ordner:
  - Windows: `%APPDATA%\Notenpult`
  - macOS: `~/Library/Application Support/Notenpult`

---

## Datenschutz

- Notenpult braucht **keine Internetverbindung** und sendet **keine Daten**: keine Statistiken, kein Konto, keine Werbung, keine automatischen Updates.
- Deine Noten, Einstellungen und Logs bleiben auf deinem Computer.
- Nur wenn du auf einen Link klickst (zum Beispiel „Herunterladen“ für MuseScore), öffnet sich die Seite in deinem Webbrowser.
- Notenpult greift auf MIDI-Geräte zu, um dein Spiel mitzuverfolgen und vorzuspielen. Die MIDI-Daten werden nur im Programm verarbeitet und nur dann in eine Datei geschrieben, wenn du das Log einschaltest.
- Für `.mscz`-Dateien startet Notenpult das auf deinem Computer installierte MuseScore im Hintergrund, um die Datei umzuwandeln.
- Nur wenn du **📡 Weitere Geräte erlauben** einschaltest, ist Notenpult in deinem lokalen Netzwerk erreichbar, und auch dann nur mit dem Code aus der angezeigten Adresse. Das zweite Gerät sieht deine Notenliste und die Noten, sonst nichts. Nichts davon geht ins Internet. Für die sichere Verbindung erzeugt Notenpult ein eigenes Zertifikat auf deinem Computer; es gilt nur für Adressen im Heimnetz.

Neue Versionen findest du auf der Seite [Releases](../../../../releases).
