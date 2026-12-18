---
#title: "--------"
author: Wolfgang Zukrigl
date: 24.09.2026
# Für Markdown-Preview-Enhanced - Pandoc-Export
colorlinks: true
#toc: true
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

# Elektronik-Laborübung - Spannungsteiler

## Ziele

*Hinweis:* Diese Übung orientiert sich an der alten Übung "Generator-Kennlinie", und verfolgt ähnliche Ziele.

1. Verfestigen der Ziele der vorigen Übung: 
  - Schaltungsaufbau, Umgang mit Multimetern.
  - Systematische Messabweichungen minimieren durch richtige Auswahl von strom- bzw. spannungsrichtiger Messung.
1. Verhalten eines Spannungsteilers, also einer "realen Quelle", bei veränderbarer Belastung selbst erleben und messen.
- Messwerttabelle und Diagramm am Computer erstellen
## Allgemeines zu veränderbaren Widerständen

- sie haben drei Anschlüsse

  ![](Bilder/010_Trimmer.jpg){width=20%}

  Quelle: [Reichelt](https://www.reichelt.de/de/de/shop/produkt/trimmpotentiometer_470_kohm_linear-232403), letzter Zugriff am 19.08.2026

  ![](Bilder/020_Trimmpotentiometer-www.megatron.de.png)

  Quelle: [Megatron](https://www.megatron.de/), Gefunden über Google-Image-Suche am 01.09.2026

- Aufbau eines Trimmpotentiometers und eines Labor-Schiebewiderstands

- Verwendung:

  - Als veränderbarer Widerstand: einen der beiden End-Anschlüsse offen lassen (oder besser: mit dem Schleifer kurzschließen)

  ![](Bilder/030_Trimmpoti-als-veraenderbarer-Widerstand.svg)

  - Als einstellbarer Spannungsteiler: End-Anschlüsse sind an der zu teilenden Spannung

  ![](Bilder/040_Trimmpoti-als-Spannungsteiler.svg)

## Schaltungsaufbau

Vorbereitungen vor dem Aufbau:

1. Suchen Sie ein ein 1$k\Omega$-Trimmpotentiometer und messen Sie den Gesamtwiderstand (zwischen den Anschlüssen 1 und 3). Um wie viel Prozent weicht der Messwert vom Nennwert 1$k\Omega$ ab?

1. Stellen Sie ein 1$k\Omega$-Trimmpotentiometer so ein, dass zwischen dem Anschluss 1 und Schleifer (=Anschluss 2) ein Drittel des (gemessenen) Gesamtwiderstandswerts und zwischen Schleifer und Anschluss 3 die restlichen zwei Drittel des Gesamtwiderstandswerts sind.

1. Bauen Sie nun folgende Schaltung auf:

   ![](Bilder/050_Messschaltung.svg)

*Hinweise:*

- Als veränderbare Last kommt eine Serienschaltung aus veränderbarem 10$k\Omega$-Trimmpotentiometer und einer LED zum Einsatz.

- Strombegrenzung beim Labornetzteil nicht vergessen (100 bis 200 mA).

- Die üblichen Regeln beachten:

  - Jedes Potenzial bzw. Netz eine Farbe (soweit möglich).  Rot für VCC, schwarz für GND.
  - Überflüssige Verbindungsleitungen vermeiden, soweit es die Übersichtlichkeit zulässt.

- Bauen Sie die Schaltung gleich so auf, dass Sie später leicht ein Amperemeter für den Laststrom $I_{aus}$ und ein Voltmeter für die Ausgangsspannung $U_{aus}$ einbauen können.

## Einbauen der Messgeräte

Mit zwei Multimetern sollen gleichzeitig der Laststrom $I_{aus}$ und die Ausgangsspannung $U_{aus}$ des Spannungsteilers gemessen werden.

Es gibt prinzipiell zwei Möglichkeiten, die Messgeräte einzubauen, die stromrichtige und die spannungsrichtige Messung:

![](Bilder/060_Messgeraete-einbauen.svg)

1. Welche der beiden Schaltungen oben ist die spannungsrichtige und welche die stromrichtige Messung?
1. Liefert bei der vorliegenden Schaltung die spannungsrichtige oder die stromrichtige Messung die genaueren Messwerte? Wählen Sie dementsprechend die richtige der beiden Messmethoden aus.
1. Bauen Sie die ausgewählte Schaltung mit den Multimetern ein.

## Messung

1. Verändern Sie den Laststrom $I_{aus}$ durch Verstellen des Trimmpotentiometers im Laststromkreis.

   Sie sehen den Strom auch durch die Helligkeit der LED.

   Welcher größtmögliche Laststrom $I_{aus, max}$ kann eingestellt werden?

1. Der Laststrom $I_{aus}$ soll in etwa acht Schritten **zwischen 0 und 2,5mA** eingestellt werden. Bei jedem Schritt sollen $I_{aus}$ und $U_{aus}$ gemessen und am Computer in einer Messwert-Tabelle notiert werden.

   Frage: Wie stellen Sie  $I_{aus} = 0$ ein?

## Auswertung

1. Erstellen Sie am Computer ein Diagramm, in dem die Ausgangsspannung $U_{aus}$ gegen den Laststrom $I_{aus}$ aufgetragen wird.

1. Da es sich um einen Geradenverlauf handelt: Bestimmen Sie die "Geradengleichung" $U_{aus} = $U_{aus,0} - R_{i} \cdot I_{aus}$ mit Hilfe des Computers.

   $U_{aus,0}$ ist die Leerlaufausgangsspannung (Ausgangsspannung bei $I_{aus} = 0$).

   $R_{i}$ der Innenwiderstand der Spannungsquelle.