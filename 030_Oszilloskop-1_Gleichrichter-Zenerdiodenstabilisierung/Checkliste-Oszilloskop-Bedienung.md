---
#title: "-----"
author: Wolfgang Zukrigl
date: 20.11.2026
# Für Markdown-Preview-Enhanced - Pandoc-Export
colorlinks: true
#toc: false
#toc-depth: 2
lang: de
papersize: A4
fontsize: 12pt
geometry: 
- left=3cm
- right=3cm
- top=2cm
- bottom=2cm
---

# Checkliste Oszilloskop

Der "Schummelzettel" steht direkt am Oszilloskop: **Vertikal – Horizontal – Trigger**: Hintereinander einstellen, und von oben nach unten!

Zuerst wird das Oszilloskop in seine **Grundeinstellungen (Default-Setup)** versetzt. Die Taste "Autoset" ist für Dummies und wird mit einer schlechten Note abgegolten – Sie funktioniert ohnehin nur in einfachen Fällen!

**Beachten Sie die angezeigten Signalverläufe während des Einstellens vorerst überhaupt nicht!**

## Vertikal-Bereich (sowohl CH1 als auch CH2)

- **Position (kleiner Drehknopf):** Pfeil am linken Rand! Die Nulllinie wird in die Bildmitte oder zumindest auf eine Gitterlinie gestellt.
- **CH1- / CH2- Menü (Taste):** Hier sind drei Dinge wichtig:
  - **Kopplungsart:** Meistens DC, nur wenn man das Signal ohne seinen Gleichanteil untersuchen möchte, dann AC.
  - **Tastkopf:** Einstellen was angeschlossen ist ...meist 1:10-Tastkopf (10x) oder BNC-Adapter (1x)
  - **Invertierung:** Einschalten, wenn wegen Masseproblematik nötig.
- **Skalierung (großer Drehknopf):** **Vorher überlegen,** welchen Wert man hier einstellt, da der ungefähre Spannungsbereich eines Signals praktisch immer bekannt ist.

Ab jetzt sollte der vertikale Bereich des Signals richtig erfasst werden (aber noch kein erkennbarer Verlauf oder ein stehendes Bild)

## Horizontalbereich

- **Position (kleiner Drehknopf):** Der Triggerzeitpunkt sollte im Bild sichtbar sein (Pfeil am oberen Rand), am besten in die Mitte stellen.
- **Menü (Taste):** ...wird fast nie benötigt → keine Einstellungen vornehmen (Möglich wäre Filterung über mehrere aufgezeichnete Bilder, Min- und Max-Werte jedes Messpunkts anzeigen, ...)
- **Skalierung (großer Drehknopf): Vorher überlegen,** welchen Wert man hier einstellt, da die ungefähre Zeitdauer (z. B. Periodendauer) eines Signals praktisch immer bekannt ist.

Ab jetzt sollte auch der Signalverlauf erkennbar sein (aber noch kein stehendes Bild). Mit der Stop- und der Run-Taste können Sie nun einzelne Bilder testweise aufnehmen. Aber: Die Trigger-Elektronik kann das besser!

## Trigger

Bei periodischen Signalen muss der Trigger nur noch eingestellt werden, wenn das Bild nicht „steht“.

- **Menü (Taste):**

 - **Typ: Flanke**
 - **Triggerquelle:** meist auf das Mess-Signal mit den "schöneren" Flanken.
 - **Triggermodus:** In Frage kommen **"Auto"** für periodische Signale und **Single-Sequence** für transiente (einmal vorkommende) Vorgänge (z.B. Einschaltvorgänge). **Normal** wird sehr selten benötigt (z.B. für Abschaltvorgänge).
   
   *Hinweis:* Single-Sequence ist bei modernen Oszilloskopen fast immer als eigene Taste am Oszilloskop vorhanden, nicht mehr im Trigger-Menü. Zusätzlich benötigt man dabei auch die **Run**-Taste und selten die **Stop**-Taste

  - **Flanke: pos./neg.** ...steigende oder fallende Flanke löst Trigger aus. 

Weitere, weniger wichtige Einstellungen:
  
  - Kopplung: Gleiche Kopplungsart wie beim Signal im Vertikalbereich.

- **Triggerlevel (Drehknopf):** Auf geeigneten Wert stellen (Pfeil am rechten Bildschirmrand).



