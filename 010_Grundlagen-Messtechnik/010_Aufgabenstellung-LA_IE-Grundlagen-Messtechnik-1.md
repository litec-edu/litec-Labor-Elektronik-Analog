---
#title: "--------"
author: Wolfgang Zukrigl
date: 29.10.2025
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

# Elektronik-Laborübung - Grundlagen Messtechnik

## Ziele

- Mit Multimetern umgehen können.
- Schaltungen aufbauen können und mit dem Steckbrett (Breadboard) umgehen können.
- Mit Labornetzteilen umgehen können (Spannung und Strombegrenzung einstellen).
- Messabweichungen durch den Einsatz von Messgeräten einschätzen können.

## Steckbrett (Breadboard)

Welche "Löcher" sind mit einander verbunden? Zeichen Sie das in Ihrer Dokumentation ein:

![](Bilder/010_Steckbrett.png)

## Widerstände

### Farbringe

Die folgenden Farben sollten Sie kennen, damit können Sie etwa zwei Drittel der üblichen Widerstandswerte bestimmen. **Denken Sie an eine Sonnenaufgang:**

- 0 Schwarz (tief in der Erde im Finsteren)
- 1 Braun (die Erde)
- 2 Rot (die aufgehende Sonne)
- 3 Orange (die nächste Stufe der Sonne)
- 4 Gelb (die Sonne selbst)

Letzter Ring: Toleranzring: Gold: 5 %. Diese haben 3 Farbringe, Braun (oft etwas dicker als die anderen und oft etwas weiter von den anderen Ringen entfernt): 1 %

Vorletzter Ring vor dem Toleranzring: Multiplikator $10^x$ bzw.: Wie viele Nullen man an die Zahl anhängen muss.

**Achtung:** Da sehr oft der erste und der letzte Ring braun sind, müssen Sie darauf achten, den Widerstand richtig herum zu halten.

![](Bilder/015_bauteil_widerstand_kennzeichnung.png)

Quelle: [Elektronik-Kompendium](https://www.elektronik-kompendium.de/sites/bau/1109051.htm)

### Bauteile besorgen

Suchen Sie sich folgende "Viertel-Watt-Widerstände": $1 k\Omega$ und $220 \Omega$. Suchen Sie sich auch für nachher eine rote 5mm-LED (oder 3mm-LED).

Fragen (Antworten / Rechnung in der Dokumentation):

1. Welche Farbringe müssen die Widerstände haben? ...Vorher überlegen!!!
1. In welchem Bereich müssen die exakten Widerstandswerte liegen, wenn Sie die erlaubte Toleranz berücksichtigen?

## Multimeter als Ohmmeter und als Diodentester

![](Bilder/030_Multimeter_with_identified_parts.svg)

Quelle: Georgesk, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Multimeter_with_identified_parts.svg)

**Bei einem Multimeter als Ohmmeter und als Diodentester:**

- Rote Strippe an V/Ohm/mA-Buchse
- Schwarze Strippe an COM-Buchse
- Auf die (sehr klein angezeigte) Einheit $\Omega$, $k\Omega$ oder $M\Omega$ oder $mV$ achten.
- Funktionsweise: Das Multimeter sendet einen Strom von 1mA von der roten Strippe durch das zu messende Bauteil und zurück über die schwarze Strippe. Die Spannung wird gemessen. Für Ohm-Messung wird der Widerstand berechnet, für Diodentest wird die Durchlassspannung angezeigt.

**Achtung:** Manche Multimeter schalten sich nicht automatisch ab. Schalten Sie diese immer aus, wenn Sie mit den Messungen fertig sind!

**Aufgabe:**

1. Messen Sie mit einem Multimeter die beiden Widerstandswerte. Liegen Sie im erlaubten Toleranz-Bereich? (Dokumentieren Sie die Messwerte in der Dokumentation)
1. Messen Sie die Durchlassspannung der LED. (Dokumentieren Sie die Messwerte in der Dokumentation). Versuchen Sie dabei beide Polungen der LED!

## Labornetzteil

Stellen Sie ein Labornetzteil auf 3,3V ein. Die Strombegrenzung stellen Sie auf etwa 100mA ein. Dadurch werden die Bauteile in der Schaltung geschützt, sollten Sie die Schaltung falsch aufbauen.

Fragen (Antworten in der Dokumentation):

1. Wie stellt man die Spannung und die Strombegrenzung ein?
1. Wie erkennt man, ob das Labornetzteil in der Strombegrenzung arbeitet?
1. Wie verhält sich ein Labornetzteil, wenn es nicht in Strombegrenzung arbeitet?
1. Wie verhält sich ein Labornetzteil, wenn es in Strombegrenzung arbeitet?
1. Was bedeuten die Beschriftungen "CC" und "CV"?

## Schaltung aufbauen

Bauen Sie die folgende Schaltung auf dem Steckbrett auf.

Hier gibt es ein paar Regeln zu berücksichtigen, die Ihnen Ihre Lehrperson erklären wird (Farben der Strippen, unnötige Verbindungen vermeiden, ...)

![](Bilder/020_Schaltung.svg)

Dokumentieren Sie den Aufbau der Schaltung mit einem Foto in der Dokumentation.

## Multimeter als Voltmeter

**Bei einem Multimeter als Voltmeter:**

- Rote Strippe an V/Ohm/mA-Buchse
- Schwarze Strippe an COM-Buchse
- Bestgeeignetsten Messbereich wählen (z.B. 20V DC), wenn das Multimeter den Messbereich nicht automatisch selbst auswählt. **Falls nicht genau bekannt, immer mit dem größtmöglichen Messbereich beginnen!!!**
- Bei Gleichspannung wird der **zeitliche Mittelwert (DC-Anteil)** der Spannung gemessen. Bei Wechselspannung wird der **Effektivwert (RMS)** der Spannung gemessen.

**Aufgabe:**

1. Messen Sie mit einem Multimeter den exakten Wert der Versorgungsspannung. Um den Unterschied zu sehen, stellen Sie einmal auf DC und einmal auf AC. Was wird bei AC angezeigt? Handelt es sich um den Effektivwert? Keine Dokumentation notwendig.

1. Zeichnen Sie an allen vier Bauteilen in der Schaltung oben Spannungspfeile ein (In Ihrer Dokumentation. Bei der Spannungsquelle ist dieser bereits eingezeichnet). **Pfeile in die richtige Richtung!!!**

1. Messen Sie mit einem Multimeter hintereinander die vier Spannungen. Dokumentieren Sie die Messwerte in der Dokumentation.

1. Wie hängen die vier Spannungen zusammen? (Dokumentieren Sie die Antwort in der Dokumentation)

## Multimeter als Amperemeter

**Bei einem Multimeter als Amperemeter:**

- Rote Strippe an V/Ohm/mA-Buchse (für Ströme bis 200mA) oder an 10A-Buchse (für Ströme bis 10A). **Achtung:** Immer richtig umstecken.
- Schwarze Strippe an COM-Buchse
- Stellschalter auf Ampere (Strom) und wieder DC oder AC einstellen.
- Es gibt wieder: Bestgeeignetsten Messbereich wählen (z.B. 200mA DC), wenn das Multimeter den Messbereich nicht automatisch selbst auswählt. **Falls nicht genau bekannt, immer mit dem größtmöglichen Messbereich beginnen!!!**

**ACHTUNG:** Ein Amperemeter ist idealerweise ein Kurzschluss, der mit entweder einer 400mA-Sicherung bzw. einer 10A-Sicherung abgesichert ist. Wenn Sie mit dem Ampermeter versehentlich einen Kurzschluss erzeugen, brennt die Sicherung durch. Diese Sicherungen sind speziell und sehr teuer. **Wir achten immer auf Folgendes:**

1. Rote Strippe nicht an die 10A-Buchse stecken, außer wir messen Ströme größer 200mA. Nach der Messung **sofort wieder zurückstecken**.
1. Den Stellschalter immer auf Volt (Spannung) stellen. Nur Umstellen, wenn tatsächlich Strom gemessen werden soll. Nach der Messung **sofort wieder zurückstellen**.
1. Strombegrenzung im versorgenden Labornetzteil so klein wie möglich einstellen. Wir benötigen selten mehr als 150mA.

**Aufgabe:**

1. Zeichnen Sie in der Schaltung oben Strompfeile ein (In Ihrer Dokumentation):

   - **Pfeile in die richtige Richtung!!!**
   - Nur so viele Ströme wie nötig, keine Ströme doppelt.

1. Messen Sie mit einem Multimeter hintereinander alle Ströme. Dokumentieren Sie die Messwerte in der Dokumentation.

1. Wie hängen die Ströme zusammen? (Dokumentieren Sie die Antwort in der Dokumentation).

## Gleichzeitige Messung von Strom und Spannung

**Aufgabe:** Messen Sie mit zwei Multimetern gleichzeitig den Strom durch den 220$\Omega$-Widerstand und die Spannung an diesem Widerstand auf zwei verschiedenen Arten:

- stromrichtig
- spannungsrichtig

Dokumentieren Sie jeweils die Messwerte. Welche der beiden Messungen ist genau, welche ist ungenau (Berechnen Sie jeweils mit dem ohmschen Gesetz den Widerstandswert und vergleichen Sie diesen mit dem vorher mit dem Ohmmeter gemessenen tatsächlichen Widerstandswert).

Zusammen mit Ihrer Lehrperson wird nun erarbeitet, wie welche *systematische Messabweichung* bei jeder der beiden Schaltungen entsteht. Außerdem wird erarbeitet, welche der beiden Messmethoden in welchen Fällen vorzuziehen ist. Dokumentieren Sie die Ergebnisse in der Dokumentation.

*Hinweise:*

1. Volt- und Amperemeter sind nicht ein idealer Leerlauf (Unterbrechung) bzw. ein idealer Kurzschluss, sondern haben **Innenwiderstände**:

   - Amperemeter: Innenwiderstand $R_A$ (typisch 200mV / Strommessbereich). Es fallen also typischerweise 200mV am Amperemeter ab! 
   - Voltmeter: Innenwiderstand $R_V$ (typisch 10 M$\Omega$)

1. Es wird immer zuerst das Amperemeter in die Schaltung eingebaut, und zwar direkt vor oder nach dem Bauteil, an dem der Strom gemessen werden soll.

1. Danach hat man prinzipiell zwei Möglichkeiten für das Voltmeter:

   - Spannung direkt am Bauteil --> Gemessene Spannung ist die tatsächliche Bauteilspannung, Gemessener Strom ist "falsch" (warum?) --> spannungsrichtig
   - Spannung an der Serienschaltung Bauteil + Amperemeter --> Gemessene Spannung ist "falsch" (warum?), Gemessener Strom ist der tatsächliche Bauteilstrom --> stromrichtig

## Ordnung im Labor

### Falsch einsortierte Bauteile

Wir verlassen das Labor **ein wenig ordentlicher**, als wir es vorgefunden haben. Bis zu drei falsch einsortierte Bauteile, die Sie während der Übung vorfinden, sortieren Sie wieder richtig ein. Weitere falsch vorgefundene Bauteile geben Sie Ihrer Lehrperson.

### Zusammenräumen

Alle Geräte und Bauteile kommen wieder **genau an ihren Platz** zurück. Verstöße dagegen werden mit sehr strengen Noten bestraft!!!

Frage: Was tut man, wenn man nicht weiß, wo etwas hingehört? ...
