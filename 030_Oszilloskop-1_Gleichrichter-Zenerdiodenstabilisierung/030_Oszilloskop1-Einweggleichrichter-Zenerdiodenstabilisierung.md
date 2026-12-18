---
#title: "--------"
author: Wolfgang Zukrigl
date: 09.10.2026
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

# Elektronik-Laborübung - Oszilloskop 1, Einweggleichrichter mit Zenerdioden-Stabilisierung

## Ziele und Inhalt

- Oszilloskop grundlegend bedienen können:

  - Vertikal-Bereich, Horizontal-Bereich, Triggerung
  - Zwei Spannungssignale gleichzeitig darstellen
  - Masse-Problematik (Die beiden Channel-Massen sind miteinander verbunden)

  Noch Nicht-Ziele (kommen erst bei späteren Übungen):

  - Funktionsgenerator
  - Masse- Erde-Problematik über PE-Leiter
  - xy-Betrieb

- Bisherige Ziele vertiefen: Schaltungsaufbau am Steckbrett

- Umwandeln von Wechsel- in Gleichspannung mit Einweggleichrichter mit Glättungskondensator und Verbesserung der Gleichspannung mit einer Zenerdioden-Stabilisierung (Zenerdioden-Stabilisierung wurde im Unterricht zu diesem Zeitpunkt schon gemacht, Gleichrichter noch nicht - ist aber aus dem Werkstatt-Unterricht bekannt)

## Aufbau der Schaltung

Bauen Sie die folgende Schaltung auf. Zu verwendende Bauteile variieren je nach Verfügbarkeit im Labor. Falls vorhanden verwenden Sie:

- Netztrafo: Sekundärspannung 9V~, 12VA
- D1: Gleichrichterdiode 1N4004 oder 1N4007
- C1: 100µF / 16V
- D2: Zenerdiode 5,6V / 250mW
- D3: rote, grüne oder gelbe LED 3mm oder 5mm.
- R1: 150 Ohm / 0,25W
- R2: 1kOhm-Trimmpotenziometer

Weitere Hinweise:

- Der veränderbare Widerstand R2 soll vorerst auf seinen Maximalwert (1kOhm) gestellt werden.
- In Serie zum Glättungskondensator C1 wird später ein Shunt-Widerstand eingebaut - Sehen Sie dafür bereits den notwendigen Platz vor.

![](Bilder/010_Schaltung-Einweggleichrichter-Zenerdiodenstabilisierung.svg)

Dokumentation: Übernehmen Sie die Schaltung in Ihre Dokumentation.

## Einschulung Oszilloskop

Nun erfolgt eine Einschulung in das Messen von Spannungen mit dem Oszilloskop durch die Lehrkraft.

Dabei wird die [Checkliste Oszilloskop-Bedienung]() verwendet. Verwenden Sie diese in ausgedruckter Form!

## Messungen - erster Teil - Gleichrichter

Messen Sie die Eingangsspannung des Einweggleichrichters $u_1(t)$ (also die Trafo-Sekundärspannung) mit CH1 und die Ausgangsspanung des Gleichrichters $u_2(t)$ gleichzeitig mit dem Oszilloskop.

**Gehen Sie systematisch bei der Einstellung des Oszilloskops vor:**

- Verwenden Sie die Checkliste!
- Triggern Sie auf das Signal mit den besser geeigneten Flanken. Triggern Sie auch testweise auf das andere Signal mit den weniger geeigneten Flanken und beschreiben Sie, was passiert.

Messungen für die Dokumentation:

1. Entfernen Sie den Glättungskondensator aus der Schaltung. 

   - Messen Sie mit den Cursors die Periodendauer und den Spitze-Spitze-Wert der Eingangsspannung.
   - Dokumentation:
     - Übertragen Sie das Oszilloskop-Bild (per USB-Stick oder nach-bearbeitetes Handy-Foto) in Ihre Dokumentation.
     - Berechnen Sie Frequenz und Effektivwert der Eingangsspannung aus den gemessenen Werten.

1. Bauen Sie nun den Glättungskondensator wieder ein: 

   - Messen Sie mit den Cursors die Welligkeit (für den gewählten Glättungskondensator)
   - Dokumentation: Oszilloskop-Bild und Angabe des Betrags der Welligkeit.

1. Verwenden Sie zwei Kondensatoren parallel. (Wie ist die Ersatz-Kapazität dieser Parallelschaltung?) Beobachten Sie die Welligkeit, wenn der zweite Kondensator parallel geschaltet und wieder entfernt wird. Dokumentation: Ein Satz mit dem Ergebnis der Beobachtung; kein Oszilloskop-Bild notwendig.

## Einschulung Strom-Messung mit Shunt und Masse-Problematik

Die Lehrkraft wird Ihnen nun erklären:

1. Wie man Ströme mit dem Oszilloskop ohne Strom-Messzange messen kann.
1. Welches Problem auftritt, wenn die zu messenden Spannungen nicht den gleichen Bezugspunkt haben, und wozu man die "Invertierung" im CH1-/CH2-Menü benötigt.

## Messungen 2. Teil - Spannung und Strom beim Glättungskondensator und Spannungseinbruch der Sinus-Spannung

1. Strom und Spannung beim Glättungskondensator: Bauen Sie einen Shunt-Widerstand (Wert 1 Ohm) in Serie zum Glättungskondensator ein. Messen Sie den Strom durch den Kondensator mit CH2 und die Spannung an ihm mit CH1 (Verbraucherzählpfeilsystem!).

1. Spannungseinbruch der Sinus-Spannung. Bauen Sie den Shunt-Widerstand nun in der Versorgungsleitung ein (Strompfad von der Sekundärwicklung des Trafos zur Diode). Messen Sie gleichzeitig die Transformator-Sekundärspannung $u_1(t)$ sowie den Wicklungsstrom (bzw. Diodenstrom).

Dokumentation:

- Übertragen Sie die beiden Oszilloskop-Bilder (per USB-Stick oder nachbearbeitetes Handy-Foto) in Ihre Dokumentation.
- Bestimmen Sie von beiden Strömen (Kondensator und Sekundärwicklung) jeweils den Maximalwert und den Minimalwert.

## Messungen 3. Teil - Zenerdioden-Stabilisierung

Messen Sie die Ein- und Ausgangsspannung der Zenerdioden-Stabilisierung gleichzeitig mit dem Oszilloskop (CH1 - Eingangsspannung $u_2(t)$, CH2 - Ausgangsspannung $u_3(t)$).

Verändern Sie nun den Lastwiderstand R2. Ab einer gewissen Belastung funktioniert die Zenerdioden-Stabilisierung nicht mehr.

1. Nehmen Sie zwei Oszilloskop-Bilder auf: Eines mit funktionierender Zenerdioden-Stabilisierung und eines mit nicht mehr funktionierender Zenerdioden-Stabilisierung. Übertragen Sie die beiden Bilder in Ihre Dokumentation.

2. Stellen Sie die Belastung wieder so ein, dass die Zenerdioden-Stabilisierung gerade noch funktioniert. Hat die Ausgangsspannung der Zenerdioden-Stabilisierung $u_3(t)$ noch eine Rest-Welligkeit? Wie können Sie diese möglichst genau mit dem Oszilloskop messen? Erstellen Sie ein entsprechendes Oszilloskop-Bild mit Cursors und nehmen Sie dieses in Ihre Dokumentation auf.
