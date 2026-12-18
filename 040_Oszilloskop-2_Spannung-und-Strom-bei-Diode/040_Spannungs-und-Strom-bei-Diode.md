---
#title: "--------"
author: Wolfgang Zukrigl
date: 25.11.2026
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

# Elektronik-Laborübung - Oszilloskop 2, Spannung und Strom bei Diode

## Ziele

- Funktionsgenerator bedienen können:

  - TTL- und Main-Output
  - Frequenz, Amplitude, Offset einstellen
  - Sinus, Rechteck, Dreieck.
  - Tastgrad (Tastverhältnis, duty cycle) einstellen

- Weiterführende Bedienung des Oszilloskops:

  - Erdschleife über PE-Leiter und Funktionsgenerator erkennen und vermeiden
  - Mathematikkanal (Differenzbildung) verwenden
  - xy-Betrieb verwenden, um Kennlinien von Bauteilen zu messen

- Bisherige Ziele vertiefen: Schaltungsaufbau am Steckbrett, allgemeine Oszilloskop-Bedienung (Vertikal- und Horizontal-Bereich, Triggerung)

- Die aus dem Theorie-Unterricht bekannte I-U-Kennlinie einer Diode, Zenerdiode oder LED in der Praxis messen und dokumentieren (Oszilloskop-Bild mit Achsen versehen).

## Schaltungsaufbau

Bauen Sie die folgende Schaltung auf. Zu verwendende Bauteile variieren je nach Verfügbarkeit. Das zu vermessende Bauteil (device under test, DUT) ist die Diode. Später werden auch eine Zenerdiode und eine LED verwendet.

![](Bilder/010_Messschaltung.svg)

- Spannungsquelle: Labornetzteil
- Device under Test: Diode 1N418, später: Zenerdiode 5,6V, LED rot, gelb oder grün.

## Einschulung Oszilloskop

Nun erfolgt eine Einschulung in die weitere Bedienung des Oszilloskops. Dabei werden die folgenden Punkte behandelt:

- Wiederholung der grundlegenden Bedienung (Vertikal- und Horizontal-Bereich, Triggerung) mit Hilfe der Checkliste.
- Wiederholung der indirekten Strom-Messung mit einem Serien-Widerstand.
- xy-Betrieb des Oszilloskops.
- Nachleucht-Zeit des Oszilloskops.

## Messung der Kennlinie der Diode

1. Messen Sie mit dem Oszilloskop mit CH1 die Spannung an der Diode und mit CH2 indirekt den Strom durch die Diode (Spannung am Serienwiderstand).

2. Verändern Sie die Eingangsspannung des Labornetzteils zwischen -5V und +5V und beobachten Sie Strom und Spannung an der Diode.

   - Wie erzeugt man mit einem Labornetzteil negative Spannungen?
   - Verhalten sich Strom und Spannung bei der Diode so, wie man es erwarten muss? Geben Sie eine Plausibilitäts-Erklärung ab.

3. Schalten Sie auf xy-Betrieb um, stellen Sie die Nachleucht-Zeit auf unendlich und verändern wieder die Eingangsspannung zwischen -5V und +5V. Beobachten Sie die Kennlinie der Diode auf dem Oszilloskop.

Dokumentation: Das Oszilloskop-Bild muss mit Achsen versehen und beschriftet in die Mitschrift aufgenommen werden. Achsen so, wie Sie das gelernt haben!

## Einschulung Funktionsgenerator

Nun erfolgt eine Einschulung in die Bedienung eines Funktionsgenerators durch die Lehrperson. Dabei werden die folgenden Punkte behandelt:

- Vorhandene Anschlüsse und deren Funktion (TTL- und Main-Output)
- Frequenz, Amplitude, Offset einstellen
- Signalform einstellen: Sinus, Rechteck, Dreieck einstellen
- 50 Ohm Innenwiderstand
- Tastverhältnis (duty cycle, Tastgrad).

## Strom- und Spannungsmessung bei der Diode mit dem Funktionsgenerator

1. Verwenden Sie als Eingangsspannung für die Messschaltung nun anstelle des Labornetzteils eine dreieckförmige Spannung mit einer Frequenz von 1 kHz, einer Amplitude von 5 V und ohne DC-Offset.

1. Messen Sie diese Eingangsspannung mit dem Oszilloskop an CH1 und die Spannung an der Diode mit CH2. Erklären Sie, ob die Spannung an der Diode sich wie erwartet verhält.

1. Bestimmen Sie im Oszilloskop-Bild die Zeitabschnitte, während der die Diode leitend ist und während der sie sperrt.

Dokumentation: Das Oszilloskop-Bild mit grob eingezeichneten Zeitabschnitten in die Mitschrift aufnehmen.

## Einschulung Oszilloskop - Mathematikkanal

Einschulung durch die Lehrperson:

- Verwenden des Mathematikkanals zur Differenzbildung

## Strom- und Spannungsmessung bei Diode mit Funktionsgenerator und Mathematikkanal

Verwenden Sie nun den Mathematikkanal des Oszilloskops und den Diodenstrom anzuzeigen.

Dokumentation: Oszilloskop-Bild mit ordentlich eingezeichneten Achsen für Strom, Spannung und Zeit, und einer Legende für die drei Kurven.

## Einschulung Masse-Problematik über PE-Leiter

Die erweiterte Masse-Problematik über den PE-Leiter wird durch die Lehrperson erklärt. Weiters wird gezeigt, wie man diese Erdschleife auftrennt und die Messung korrekt durchführt.

## Messung der Kennlinie der Diode mit Funktionsgenerator und x-y-Betrieb

1. Verhindern Sie für die folgende Messung die Erdschleife.

2. Messen Sie mit CH1 die Spannung an der Diode und mit CH2 indirekt den Strom durch die Diode (Spannung am Serienwiderstand). Schalten Sie auf xy-Betrieb um, verwenden Sie eine geeignete Nachleucht-Zeit.

Dokumentation: Das Oszilloskop-Bild muss mit Achsen versehen und beschriftet in die Mitschrift aufgenommen werden.

## Weitere Bauteile

Tauschen Sie die Diode gegen andere Bauteile aus, z.B. eine Zenerdiode oder eine LED. Erhöhen Sie bei Bedarf die Amplitude der Dreieck-Spannung.

Dokumentation

- Keine Oszilloskop-Bilder notwendig
- Erläutern Sie kurz, welche Unterschiede Ihnen zwischen den Kennlinien der drei Bauteile auffallen (Sie kennen diese Unterschiede bereits aus dem Theorie-Unterricht).
