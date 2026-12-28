# pySTATIK

**Statik lernen, ausprobieren und verstehen.** Ein Lernprogramm für Windows, in 2D und 3D · Beta · [English below](#english)

[**⬇ Neueste Version herunterladen**](https://github.com/srdd8/pySTATIK/releases/latest)

> [!WARNING]
> **Nicht für Ziviltechniker\*innen und echte Bauvorhaben geeignet!**
> pySTATIK ist ein Lernprojekt und keine geprüfte Software. Keine unabhängige Fachperson hat die Berechnungen und Pläne kontrolliert. Bitte Ergebnisse immer selbst nachrechnen.

![Halle im 3D-System mit Schnee- und Windlasten](bilder/3d-halle.png)

## So sieht es aus

**Balken:** Lasten und Lager mit der Maus ziehen und sofort sehen, was sich ändert.

![Balken mit Lasten, Biegelinie und Querkraftverlauf](bilder/balken.png)

**Pläne:** Zum Beispiel ein Bewehrungsplan für ein Einzelfundament, mit Biegeformen und Stahlliste.

![Bewehrungsplan für ein Einzelfundament mit Stahlliste](bilder/plan.png)

**PDF-Bericht:** Eingaben, System, Ergebnisse und Rechenweg in einem Dokument.

<img src="bilder/pdf-bericht.png" alt="Erste Seite eines PDF-Berichts für eine Halle" width="600">

## Was kann das Programm?

**Systeme in 2D**

- Balken mit frei wählbaren Lagern, Gelenken und Lasten
- Fachwerk
- Rahmen / Halle
- Dreigelenkbogen (Parabel)
- Seiltragwerk (Parabelseil)
- Wandlager, das nur waagrecht hält, für Fachwerk und Rahmen (auch im 3D-System)

**3D-System (Beta)**

- Rahmen, Fachwerke, Decken und Wände mit der Maus modellieren
- Geschosse mit einem Knopf mehrmals übereinander stellen
- Stahlbeton mit nötiger Bewehrung, Öffnungen und Fundamenten
- Nachweise, Rechenwege und PDF-Bericht

**Pläne (Beta)**

- Schalungs- und Bewehrungspläne für Fundamente, Stützen, Balken, Decken, Wände und Stiegen
- Tragwerksplan mit Grundrissen, Schnitten und Positionsliste aus dem 3D-System, bis A0
- DXF für AutoCAD und andere CAD-Programme speichern oder als Unterlage laden (nur mit Schlüssel)

**Bemessung und Nachweise**

- Stahl, Stahlbeton und Holz, vereinfacht nach den Eurocodes
- Verbindungen: Schrauben, Schweißnähte, Kopfplattenstoß, Rahmenecke, Stützenfuß, Fundament
- Knicken, Biegedrillknicken und Lastkombinationen nach EN 1990
- Querkraft ohne Bügel, im 3D-System auch für Fundamente
- Durchstanzen bei Decken und Einzelfundamenten, für Innen-, Rand- und Eckstützen

**Lernen und Üben**

- Rechenwege Schritt für Schritt, zum Beispiel Mohr und Ritterschnitt
- 26 Themen mit Zufallsaufgaben, Lernfortschritt und Aufgabenblättern als PDF
- Lexikon: Ein Klick auf ein farbiges Formelzeichen erklärt es
- Varianten vergleichen, Materialliste, Projektmappe und PDF-Bericht

Die Oberfläche gibt es auf Deutsch und Englisch, hell oder dunkel. **Beta** heißt: Diese Bereiche sind neu und können Fehler enthalten.

## Installation

**Voraussetzung:** Windows 10 (ab Version 1809) oder Windows 11, 64 Bit. Python wird nicht benötigt.

1. [Neueste Version](https://github.com/srdd8/pySTATIK/releases/latest) öffnen.
2. Die Datei mit der Endung `-Setup.exe` herunterladen und starten. Das Setup gibt es auf Deutsch und Englisch, pySTATIK startet dann gleich in dieser Sprache.
3. Falls Windows warnt: **Weitere Informationen → Trotzdem ausführen**. Die Warnung kommt, weil das Programm nicht signiert ist.

Lieber ohne Installation? ZIP herunterladen, zuerst ganz entpacken und dann `pySTATIK.exe` starten.

Lade pySTATIK nur von dieser Seite herunter.

**Update:** Das neue Setup starten, es ersetzt die alte Version. Dein Schlüssel bleibt gültig, und alte Dateien lassen sich weiter öffnen. Was neu ist, steht beim jeweiligen [Release](https://github.com/srdd8/pySTATIK/releases).

## Demo und Schlüssel

Ohne Schlüssel läuft pySTATIK 7 Tage als Demo. Einige Funktionen sind dabei gesperrt, zum Beispiel DXF, und PDF-Berichte tragen ein Wasserzeichen. Danach brauchst du einen Schlüssel. Du kannst ihn direkt im Programm anfragen oder an pystatik.info@gmail.com schreiben.

Ein Schlüssel kann auch für einen bestimmten PC oder für die Domäne einer Schule oder Firma gelten.

## Internet und Datenschutz

Zum Freischalten brauchst du einmal Internet, danach läuft pySTATIK auch ohne. Ist eine Rechnung fehlerhaft, kann pySTATIK dich warnen und sie abschalten, bis es ein Update gibt. Dafür braucht es ebenfalls Internet.

Was pySTATIK speichert und lädt, steht im Programm unter **Datei → Hilfe**.

## Fehler gefunden?

Am einfachsten im Programm über **Datei → Hilfe → Fehler melden** oder per E-Mail an pystatik.info@gmail.com. Du kannst auch ein [Issue](https://github.com/srdd8/pySTATIK/issues) anlegen. Hilfreich sind:

- die Version von pySTATIK
- der Fehlercode, falls einer angezeigt wird
- das System und die eingegebenen Werte
- das angezeigte und das erwartete Ergebnis, am besten mit Handrechnung

Issues sind öffentlich. Bitte keine persönlichen Daten hineinschreiben.

## Quellcode

Der Quellcode ist nicht öffentlich. Dieses Repo dient für Downloads und Fehlermeldungen. Die Textdateien hier gehören zum Programm.

---

## English

**Learn, explore and understand structural analysis.** A learning tool for Windows, in 2D and 3D · Beta

[**⬇ Download the latest version**](https://github.com/srdd8/pySTATIK/releases/latest)

> [!WARNING]
> **Not suitable for professional engineers or real construction projects!**
> pySTATIK is a learning project, not verified software. No independent expert has checked its calculations and drawings. Please always verify the results yourself.

![Hall in the 3D system with snow and wind loads](bilder/3d-halle.png)

More [screenshots](#so-sieht-es-aus) are in the German section above. The program itself is also available in English.

### Features

- **2D systems:** beams, trusses, frames, three-hinged arches and cables; wall supports that hold horizontally only
- **3D system (beta):** model frames, trusses, slabs and walls with the mouse, including storeys, reinforced concrete and foundations
- **Drawings (beta):** formwork and reinforcement drawings, structural drawings up to A0, DXF import and export (key required)
- **Design checks:** steel, concrete and timber, simplified and based on the Eurocodes; connections, buckling and load combinations; shear without stirrups and punching shear for slabs and pad foundations
- **Learning:** step-by-step solutions, 26 practice topics with random exercises, progress tracking, PDF worksheets and a glossary

**Beta** means: these areas are new and may contain errors.

### Installation

**Requirements:** Windows 10 (version 1809 or later) or Windows 11, 64-bit. Python is not needed.

1. Open the [latest version](https://github.com/srdd8/pySTATIK/releases/latest).
2. Download and run the file ending in `-Setup.exe`. The setup is available in German and English, and pySTATIK then starts in that language.
3. If Windows shows a warning: **More info → Run anyway**. The warning appears because the program is not signed.

Prefer not to install anything? Download the ZIP file, extract it completely first and then run `pySTATIK.exe`.

Only download pySTATIK from this page.

**Updating:** Run the new setup, it replaces the old version. Your key stays valid, and old files can still be opened.

### Demo and key

Without a key, pySTATIK runs as a 7-day demo. Some features, such as DXF, are locked, and PDF reports carry a watermark. After that you need a key. You can request one directly in the program or write to pystatik.info@gmail.com.

A key can also be valid for a specific PC or for the domain of a school or company.

### Internet and privacy

You need internet access once to activate your key. After that, pySTATIK also works offline. If a calculation turns out to be wrong, pySTATIK can warn you and disable it until an update is available. This also requires internet access.

See **File → Help** in the program for what pySTATIK stores and downloads.

### Found a problem?

In the program, go to **File → Help → Report a problem**, or write to pystatik.info@gmail.com. You can also open an [issue](https://github.com/srdd8/pySTATIK/issues). Please include the version, the error code if there is one, your input values, and the displayed and expected results. Issues are public, so please leave out personal data.

### Source code

The source code is not public. This repository is for downloads and problem reports. The text files here belong to the program.
