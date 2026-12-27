# Shining Force III Scenario 1–3 – German Translation / Deutsche Übersetzung

**[English](#english) | [Deutsch](#deutsch)**

Version: 1.0 (2026-12-26)

[![Video zur deutschen Übersetzung / Video about the German translation](https://img.youtube.com/vi/FxRRq78VEG8/maxresdefault.jpg)](https://youtu.be/FxRRq78VEG8)

Video (Deutsch / German): https://youtu.be/FxRRq78VEG8

| | | |
|---|---|---|
| ![Titelbild Szenario 1](SF3_DE_1_Titel_320x224.png) | ![Titelbild Szenario 2](SF3_DE_7_Titel_Szenario_2_320x224.png) | ![Titelbild Szenario 3](SF3_DE_8_Titel_Szenario_3_320x224.png) |
| ![Dialog in Szenario 2](SF3_DE_2_Dialog_320x224.png) | ![Kampf in Szenario 1](SF3_DE_3_Kampf_320x224.png) | ![Kampfkarte in Szenario 3](SF3_DE_4_Kampfkarte_320x224.png) |
| ![Statusbildschirm](SF3_DE_5_Status_320x224.png) | ![Komfort-Menü](SF3_DE_6_Komfort_Menue_320x224.png) | ![Laden in Szenario 1](SF3_DE_9_Laden_320x224.png) |
| ![Kapitelkarte in Szenario 1](SF3_DE_10_Szenario_1_Kapitelkarte_320x224.png) | ![Kapitelkarte in Szenario 2](SF3_DE_13_Szenario_2_Kapitelkarte_320x224.png) | ![Kapitelkarte in Szenario 3](SF3_DE_16_Szenario_3_Kapitelkarte_320x224.png) |
| ![Dialog in Szenario 1](SF3_DE_11_Szenario_1_Dialog_320x224.png) | ![Dialog in Szenario 2](SF3_DE_14_Szenario_2_Dialog_320x224.png) | ![Namenswahl zu Beginn von Szenario 3](SF3_DE_17_Szenario_3_Namenswahl_320x224.png) |
| ![Kampftechnik in Szenario 1](SF3_DE_12_Szenario_1_Technik_320x224.png) | ![Kampftechnik in Szenario 2](SF3_DE_15_Szenario_2_Technik_320x224.png) | ![Kampf in Szenario 3](SF3_DE_18_Szenario_3_Kampf_320x224.png) |

---

## English

Complete German fan translation of all three scenarios of **Shining Force III** (Sega Saturn, 1997/1998), built on the Japanese discs, plus quality-of-life features:

1. Scenario 1: **Der Titan der Hauptstadt**
2. Scenario 2: **Das gejagte Götterkind**
3. Scenario 3: **Der finstere Tempel im Eis**

### Please read first

- **Not fully played through.** I have not played the three scenarios from start to finish. An automated test run in an emulator loaded every scene and every battle, with no crash caused by the translation or the added features. Minor text or display errors are still possible. Save often and keep several saves.
- **Only COMPLETE saves carry over to the next scenario.** After finishing a scenario, the game writes a final save marked COMPLETE. The next scenario only offers these saves for import, not regular ones. So save when the game asks you to after the credits.
- **Mind the save space.** The Saturn's internal memory holds only 32 KB. A Scenario 2 save needs about 16 KB, a Scenario 3 save about 24 KB. They do not fit together. Free up space before saving or use a backup memory cartridge (not a problem in the YMIR emulator, thanks to its Backup Memory Manager).

### The translation

- All dialogue, menus, system messages, items, spells, techniques, enemies and the credits are in German, about 19,800 texts in total.
- Title screens, chapter cards, ending screens and the loading message were redrawn in German.
- Umlauts and ß are displayed correctly, using a new narrow font.
- Characters and places use the official English names (Synbios, Medion, Julian, Saraband …). Items, spells and techniques are translated.

### Quality-of-life features

Open **Konfig** in the game and press **L** or **R** to reach the **Komfort** page. The settings are stored in your save.

| Setting | Options | Default | Effect |
|---|---|---|---|
| EP + Gold | 1x / 2x / 100 EP | 1x | More experience and gold from battles. With "100 EP", every action of your own characters gives a level-up and gold counts double. Moving and waiting are not actions. |
| Kampfsequenzen | Normal / Mit Start / Schnell | Normal | Speeds up battle animations, either while Start is held or always. |
| Szenen Dialoge | Normal / Mit Start überspringen | Mit Start überspringen | Hold Start to run through a scene without text and pauses. Yes/no questions still stop. |
| Sprechernamen | An / Aus | An (on) | Shows the speaker's name next to the portrait. |
| Armageddon | An / Aus | An (on) | Press **L + R** during your own turn and confirm: all enemies are defeated, without EXP. |

Note on Armageddon: some battles do not end when all enemies are defeated, mostly in Scenario 3. Save first.

Some bugs of the Japanese original were fixed as well, including hangs while loading and dialogue windows covering the portrait.

### What you need

**The game is not included.** You need your own images of the Japanese discs as BIN/CUE with separate tracks (Redump format), on Windows. You can also patch only one or two of the scenarios.

| | File | Size | CRC32 |
|---|---|---|---|
| 1 | `Shining Force III - Scenario 1 - Outo no Kyoshin (Japan) (Track 1).bin` | 247,987,824 bytes | `DFAEE920` |
| 2 | `Shining Force III - Scenario 2 - Nerawareta Miko (Japan) (Track 1).bin` | 307,023,024 bytes | `D88476EE` |
| 3 | `Shining Force III - Scenario 3 - Hyouheki no Jashinguu (Japan) (Track 1).bin` | 508,594,128 bytes | `E6F03EAB` |

- Plus the matching `… (Track 2).bin` for each (1,818,096 bytes, CRC32 `8C119B40`, the same for all three scenarios).
- Matching versions: Scenario 1 GS-9175 V1.006, Scenario 2 GS-9188 V1.003 (first print, **not** Rev A), Scenario 3 GS-9203 V1.001.
- US and EU discs and discs that are already patched will not work.
- Free disk space: about 1.1 GB for all three scenarios.

### How to apply the patch

1. Extract everything from `SF3_DE_Patch.zip` into one folder.
2. Put the BIN files of your discs (Track 1 and Track 2) into the same folder. The file names must match the table above.
3. Double-click `apply_patch.bat`. It checks the originals, applies the patches and checks the result. Each scenario must end with "Pruefsumme OK." (checksum OK).
4. Start `SF3 Szenario 1 Deutsch.cue` (or 2 or 3) in your emulator.

Your original files are not changed.

By hand, example for Scenario 1:

```
xdelta3.exe -d -s "Shining Force III - Scenario 1 - Outo no Kyoshin (Japan) (Track 1).bin" SF3_Szenario_1_Deutsch_v1.0.xdelta "SF3 Szenario 1 Deutsch (Track 1).bin"
```

Then copy the Track 2 file and rename it to `SF3 Szenario 1 Deutsch (Track 2).bin`.

Expected result for Track 1:

| | Size | CRC32 | SHA-1 |
|---|---|---|---|
| 1 | 248,039,568 bytes | `C86C0EC3` | `e2814259c783d6453c3311e9495369fe9db897d3` |
| 2 | 307,077,120 bytes | `9BC63FEE` | `58fd490b0033d18772260e6ef2dde518cc9997b7` |
| 3 | 508,650,576 bytes | `D055E566` | `24694cd26894c22b238f8d498af62e19c69712d6` |

### Notes

- Tested in the [Ymir](https://github.com/StrikerX3/Ymir) emulator and on real hardware: all three scenarios run on a Saturn with Pseudo Saturn Kai Lite, from burned CD-Rs.
- If the game freezes in Ymir after battle actions, the emulator settings are the cause, and the Japanese original is affected too. This works for me: SH-2 cache emulation on, CD read speed 4x, hardware acceleration off, VDP1 and VDP2 not threaded.
- Found a mistake? Please report it by email to rgbretrogaming@protonmail.com, with a screenshot and, if possible, the place in the game.

### Use of AI

The AI Claude by Anthropic was used for this project. The creative decisions were always mine.

### Credits

- **Karlhungus (Marcel)** – project lead, creative decisions, testing (rgbretrogaming@protonmail.com / [youtube.com/@rgbretrogaming](https://www.youtube.com/@rgbretrogaming))
- **Claude (Anthropic)** – AI support
- **Shining Force III Translation Project** (https://sf3trans.shiningforcecentral.com/) – the English texts served as a comprehension aid for Scenarios 1 and 2
- **Ymir** by StrikerX3 – emulator used for testing
- **xdelta3** by Joshua MacDonald (https://github.com/jmacd/xdelta) – patch tool
- Fonts of the German title screens: Alegreya and Crimson Pro (SIL Open Font License)

### Legal

This is an unofficial fan project and not affiliated with SEGA. The package contains only patches, not a playable game. You need your own legally obtained copy. Shining Force is a trademark of SEGA.

---

## Deutsch

Vollständige deutsche Fan-Übersetzung aller drei Szenarien von **Shining Force III** (Sega Saturn, 1997/1998) auf Basis der japanischen Discs, dazu Komfort-Funktionen:

1. Szenario 1: **Der Titan der Hauptstadt**
2. Szenario 2: **Das gejagte Götterkind**
3. Szenario 3: **Der finstere Tempel im Eis**

### Bitte zuerst lesen

- **Nicht komplett durchgespielt.** Ich habe die drei Szenarien nicht von Anfang bis Ende durchgespielt. In einem automatischen Testlauf im Emulator wurden alle Szenen und alle Schlachten geladen, dabei gab es keinen Absturz durch die Übersetzung oder die Komfort-Funktionen. Kleinere Fehler in Text oder Darstellung sind trotzdem möglich. Speichere regelmäßig und in mehreren Spielständen.
- **Übernahme ins nächste Szenario nur mit COMPLETE-Spielständen.** Nach dem Ende eines Szenarios legt das Spiel einen Abschluss-Spielstand an, der mit COMPLETE gekennzeichnet ist. Nur solche Spielstände bietet das nächste Szenario zur Übernahme an, normale Spielstände nicht. Speichere also nach dem Abspann, wenn das Spiel danach fragt.
- **Auf den Speicherplatz achten.** Der interne Speicher des Saturn fasst nur 32 KB. Ein Spielstand von Szenario 2 braucht ca. 16 KB, einer von Szenario 3 ca. 24 KB. Beide zusammen passen nicht hinein. Schaffe vor dem Speichern Platz oder nutze ein Speichermodul (Im YMIR Emulator kein Problem im Backup Memory Manager).

### Die Übersetzung

- Alle Dialoge, Menüs, Systemtexte, Gegenstände, Zauber, Techniken, Gegner und der Abspann sind deutsch, zusammen rund 19.800 Texte.
- Titelbilder, Kapitelkarten, Schlussbilder und Ladeanzeige wurden deutsch neu gestaltet.
- Umlaute und ß werden richtig angezeigt, dazu kommt eine schmalere Schrift.
- Figuren und Orte tragen die offiziellen englischen Namen (Synbios, Medion, Julian, Saraband …). Gegenstände, Zauber und Techniken sind eingedeutscht.
- Fenster und Spalten wurden an die längeren deutschen Wörter angepasst.

### Komfort-Funktionen

Im Spiel **Konfig** öffnen und mit **L** oder **R** auf die Seite **Komfort** wechseln. Die Einstellungen werden im Spielstand gespeichert.

| Einstellung | Auswahl | Ab Werk | Wirkung |
|---|---|---|---|
| EP + Gold | 1x / 2x / 100 EP | 1x | Mehr Erfahrung und Gold aus Kämpfen. Bei „100 EP“ bringt jede Aktion einer eigenen Figur einen Levelaufstieg, Gold zählt doppelt. Bewegen und Warten sind keine Aktion. |
| Kampfsequenzen | Normal / Mit Start / Schnell | Normal | Beschleunigt die Kampfanimationen, entweder solange Start gehalten wird oder immer. |
| Szenen Dialoge | Normal / Mit Start überspringen | Mit Start überspringen | Start halten: Die Szene läuft ohne Texte und Pausen durch. Ja/Nein-Fragen halten an. |
| Sprechernamen | An / Aus | An | Zeigt den Namen neben dem Porträt. |
| Armageddon | An / Aus | An | Im eigenen Zug **L + R** drücken und bestätigen: Alle Gegner sind besiegt, ohne EP. |

Hinweis zu Armageddon: Manche Kämpfe enden nicht dadurch, dass alle Gegner besiegt sind, vor allem in Szenario 3. Speichere vorher.

Zusätzlich behoben wurden Fehler, die schon im japanischen Original stecken, darunter Hänger beim Laden und Dialogfenster, die das Porträt verdecken.

### Was du brauchst

**Das Spiel ist nicht enthalten.** Du brauchst eigene Abbilder deiner japanischen Discs als BIN/CUE mit getrennten Spuren (Redump-Format) unter Windows. Du kannst auch nur ein oder zwei Szenarien patchen.

| | Datei | Größe | CRC32 |
|---|---|---|---|
| 1 | `Shining Force III - Scenario 1 - Outo no Kyoshin (Japan) (Track 1).bin` | 247.987.824 Byte | `DFAEE920` |
| 2 | `Shining Force III - Scenario 2 - Nerawareta Miko (Japan) (Track 1).bin` | 307.023.024 Byte | `D88476EE` |
| 3 | `Shining Force III - Scenario 3 - Hyouheki no Jashinguu (Japan) (Track 1).bin` | 508.594.128 Byte | `E6F03EAB` |

- Dazu jeweils die Datei `… (Track 2).bin` (1.818.096 Byte, CRC32 `8C119B40`, bei allen drei Szenarien gleich).
- Passende Fassungen: Szenario 1 GS-9175 V1.006, Szenario 2 GS-9188 V1.003 (Erstausgabe, **nicht** Rev A), Szenario 3 GS-9203 V1.001.
- US- und EU-Discs sowie bereits gepatchte Discs funktionieren nicht.
- Freier Speicherplatz: rund 1,1 GB für alle drei Szenarien.

### Patch anwenden

1. Den ganzen Inhalt von `SF3_DE_Patch.zip` in einen Ordner entpacken.
2. Die BIN-Dateien deiner Discs (Track 1 und Track 2) in denselben Ordner legen. Die Dateinamen müssen wie oben lauten.
3. `apply_patch.bat` doppelklicken. Die Datei prüft die Originale, wendet die Patches an und prüft das Ergebnis. Bei jedem Szenario muss „Pruefsumme OK.“ stehen.
4. `SF3 Szenario 1 Deutsch.cue` (bzw. 2 oder 3) im Emulator starten.

Deine Original-Dateien werden nicht verändert.

Von Hand, Beispiel für Szenario 1:

```
xdelta3.exe -d -s "Shining Force III - Scenario 1 - Outo no Kyoshin (Japan) (Track 1).bin" SF3_Szenario_1_Deutsch_v1.0.xdelta "SF3 Szenario 1 Deutsch (Track 1).bin"
```

Danach die Track-2-Datei kopieren und in `SF3 Szenario 1 Deutsch (Track 2).bin` umbenennen.

Erwartetes Ergebnis für Track 1:

| | Größe | CRC32 | SHA-1 |
|---|---|---|---|
| 1 | 248.039.568 Byte | `C86C0EC3` | `e2814259c783d6453c3311e9495369fe9db897d3` |
| 2 | 307.077.120 Byte | `9BC63FEE` | `58fd490b0033d18772260e6ef2dde518cc9997b7` |
| 3 | 508.650.576 Byte | `D055E566` | `24694cd26894c22b238f8d498af62e19c69712d6` |

### Hinweise

- Getestet im Emulator [Ymir](https://github.com/StrikerX3/Ymir) und auf echter Hardware: Alle drei Szenarien laufen auf einem Saturn mit Pseudo Saturn Kai Lite, von gebrannten CD-Rs.
- Friert das Spiel in Ymir nach Kampfhandlungen ein, liegt das an den Einstellungen und betrifft auch das japanische Original. Bei mir läuft es so: SH-2-Cache-Emulation an, CD-Lesegeschwindigkeit 4x, Hardware-Beschleunigung aus, VDP1 und VDP2 nicht in eigenen Threads.
- Fehler gefunden? Bitte mit Screenshot und möglichst der Stelle im Spiel als Email an rgbretrogaming@protonmail.com melden.

### Einsatz von KI

Für dieses Projekt wurde die KI Claude von Anthropic verwendet. Die kreativen Entscheidungen lagen dabei immer bei mir.

### Credits

- **Karlhungus (Marcel)** – Projektleitung, kreative Entscheidungen, Tests (rgbretrogaming@protonmail.com / [youtube.com/@rgbretrogaming](https://www.youtube.com/@rgbretrogaming))
- **Claude (Anthropic)** – KI-Unterstützung
- **Shining Force III Translation Project** (https://sf3trans.shiningforcecentral.com/) – die englischen Texte dienten bei Szenario 1 und 2 als Verständnishilfe
- **Ymir** von StrikerX3 – Emulator für die Tests
- **xdelta3** von Joshua MacDonald (https://github.com/jmacd/xdelta) – Patch-Programm
- Schriften der deutschen Titelbilder: Alegreya und Crimson Pro (SIL Open Font License)

### Rechtliches

Dies ist ein inoffizielles Fan-Projekt ohne Verbindung zu SEGA. Das Paket enthält nur Patches und kein spielbares Spiel. Du brauchst deine eigene, legal erworbene Kopie. Shining Force ist eine Marke von SEGA.
