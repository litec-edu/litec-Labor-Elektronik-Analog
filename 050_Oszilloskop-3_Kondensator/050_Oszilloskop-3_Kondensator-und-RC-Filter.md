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

# Elektronik-Laborübung - Oszilloskop 3, Kondensator, RC-Filter

## Ziele

- Weiterführende Bedienung des Oszilloskops:

  - Single-Sequence-Mode für Einschaltvorgänge und Ausschaltvorgänge ohne Schwingungen

- Bisherige Ziele vertiefen: Schaltungsaufbau am Steckbrett, allgemeine Oszilloskop-Bedienung (Vertikal- und Horizontal-Bereich, Triggerung), Labornetzteil und Funktionsgenerator richtig bedienen.

- Das aus dem Theorie-Unterricht bekannte Verhalten eines Kondensators in der Praxis messen:

  **Ein Kondensator verhält sich wie eine Spannungsquelle, deren Wert sich langsam ändert, wenn der Kondensator ge- oder entladen wird. Die Spannung kann sich nicht sprungartig ändern.**

## Teil 1 - Ladevorgang mit Konstantstrom

1. Bauen Sie die folgende Schaltung auf **nachdem** Sie das Labornetzteil auf möglichst genau 100mA Strombegrenzung eingestellt haben. Das Labornetzteil wird heute im CC-Modus als Konstantstromquelle verwendet. (Die Spannung wird vom Labornetzteil automatisch so eingestellt, dass der Strom 100mA beträgt.)

![](Bilder/010_Messschaltung-mit-Konstantstrom.svg)

2. Oszilloskop anschließen und einstellen:

   - Schließen Sie das Oszilloskop so an, dass Sie die Spannung am Kondensator mit CH1 und den Strom durch ihn (also die Spannung am Shunt) mit CH2 messen. Welche Einstellung ist dabei unbedingt erforderlich?

   - Vertikal-Bereich: Sie müssen nun das Oszilloskop "blind" einstellen. Die erwartete maximale Kondensatorspannung ist 10V (maximale Spannung des Labornetzteils). Der erwartete maximale Kondensatorstrom ist 100mA (eingestellter Begrenzungsstrom des Labornetzteils). 

   - Horizontal-Bereich: Berechnen Sie mit der bekannten Formel $i_C = C \cdot \frac{\Delta u_C}{\Delta t}$ die benötigte Zeit für den Ladevorgang. Wie lange dauert es, bis der Kondensator mit 100mA von 0V auf 10V aufgeladen ist? Stellen Sie die Horizontal-Skalierung entsprechend ein. 

   - Triggerung: Verwenden Sie die Kondensatorspannung als Signal für die Trigger-Elektronik (die Spannung am Shunt würde sich zwar sprungartig ändern, aber sie ist sehr klein und eignet sich daher nicht für die Triggerung). Stellen Sie den Trigger-Level vernünftig ein.

3. Nehmen Sie nun mit einer Single-Sequence einen Kondensator-Ladevorgang mit dem Oszilloskop auf.

4. Nehmen Sie auch einen Entladevorgang mit einer Single-Sequence auf. Was muss bei der Triggerung umgestellt werden? Was beim Horizontalbereich?

   *Tipp:* Da das Entladen über nur einen Widerstand erfolgt, können Sie (trotz der LED) die Zeitkonstante für den Entladevorgang mit der bekannten Formel $\tau = R \cdot C$ berechnen. Der Ausgleichsvorgang dauert ca. $5 \cdot \tau$.

## Teil 2 - Laden mit natürlichem Ausgleich

### Theoretischer Background

Sobald das Laden bzw. Entladen nicht mit einem konstanten Strom, sondern über Spannungsquellen und Serienwiderstände erfolgt, findet der Lade- bzw. Entladevorgang ein natürliches Ende: Der Ladestrom wird mit der Zeit immer kleiner, bis er schließlich null wird und sich die Kondensatorspannung nicht mehr ändert.

Für eine händische Berechnung dieses **End-Zustands** würde man wegen $i_C(t \rightarrow \infty)=0$ den Kondensator **als Unterbrechung** betrachten. Während des Ladevorgangs betrachtet man den Kondensator als Spannungsquelle, deren Wert sich langsam ändert, bei erfolgtem Ausgleich ist der Kondensator eine Spannungsquelle, deren Wert sich so eingestellt hat, dass sie keinen Strom liefert bzw. aufnimmt.

Wenn ein Lade- bzw. Entladevorgang an einer Spannungsquelle nur über einen einzelnen Widerstand erfolgt, kann man die Zeitkonstante $\tau = R \cdot C$ berechnen. Der Ausgleichsvorgang dauert ca. $5 \cdot \tau$.

### Praktische Umsetzung

1. Bauen Sie die folgende Schaltung auf (Das Labornetzteil wird diesmal als Spannungsquelle verwendet, die Strombegrenzung von 100mA wird nie erreicht):

![](Bilder/020_Messschaltung-mit-Konstantspannung.svg)

*Tipp:* Die LED wird aus dem Entladekreis entfernt und es wird ein 100 Ohm Widerstand in den Ladekreis geschaltet.

Nehmen Sie nun wieder mit dem Oszilloskop Kondensatorspannung und -strom für einen Lade- sowie für einen Entladevorgang auf.

## Teil 3 - Rechteckspannung an RC-Glied

Ab jetzt werden periodische Signale verwendet, der Triggermodus ist wieder "Auto".

Bauen Sie die folgende Messschaltung auf

![](Bilder/030_Messschaltung-RC-Glied-an-Funktionsgenerator.svg)

Schließen Sie das Oszilloskop folgendermaßen an und treffen Sie folgende Einstellungen.

- Eingangsspannung mit CH1
- Kondensatorspannung mit CH2
- Triggern Sie auf das Signal mit den steileren Flanken
- Verwenden Sie den Mathematikkanal um den Kondensatorstrom (=Spannung am Widerstand) zu messen.

### Messen der Zeitkonstante

Wenn nach dem Beginn eines Ausgleichsvorgangs die Kondensatorspannung auf 63% des Maximalwertes angestiegen ist, ist seit dem Beginn des Ausgleichsvorgangs eine Zeitkonstante $\tau = R_1 \cdot C_1$ vergangen.

Verwenden Sie die horizontalen Cursor und stellen Sie sie auf die Spannungspegel 0% und 63%. Verändern Sie die Horizontalskalierung so, dass Sie die Zeit-Differenz zwischen den Schnittpunkten der Cursor mit dem Kondensatorspannungsverlauf möglichst genau ablesen können. Diese Zeitdifferenz ist die Zeitkonstante $\tau$.

Dokumentation:

- Oszilloskop-Bild mit Cursoren 
- Die damit abgelesene Zeitkonstante $\tau$
- Vergleich der gemessenen Zeitkonstanten mit der theoretisch berechneten Zeitkonstante $\tau = R_1 \cdot C_1$ (die sich ergeben würde, wenn die Bauteile keine Toleranzen hätten).

## Teil 4 - Sinusspannung an RC-Glied

Gleicher Messaufbau wie in Teil 3. Aber ändern Sie am Funktionsgenerator:

- Sinusförmige Ausgangssspannung
- Frequenz: Stellen Sie die Grenzfrequenz $f_g = \frac{1}{2 \pi R_1 C_1}$ des RC-Filters ein.

Messen Sie mit den Cursors:

- Die Spitze-Spitze-Werte der Eingangsspannung, der Ausgangsspannung und des Kondensatorstroms (entspricht der Spannung am Widerstand).
- Die Periodendauer der Eingangsspannung (die Periodendauer der anderen Signale ist die gleiche und muss daher nicht gemessen werden).
- Die Phasenverschiebung zwischen: 

  - Eingangsspannung und Kondensatorspannung (=Filterausgangsspannung)
  - Kondensatorspannung und Kondensatorstrom
