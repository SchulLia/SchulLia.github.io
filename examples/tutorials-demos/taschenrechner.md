<!--
author: SchulLia
version: 0.0.1
language: de
mode: Slides
comment: Den LiaScript-Taschenrechner am Antwortfeld öffnen und Ergebnisse in ein Quiz übernehmen.
tags: Mathematik, Taschenrechner, Brüche, Tutorial
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-calculator/2d89ed4e25dcb4f2db2f3405680fa13002df58f4/README.md
-->

# Taschenrechner

Öffne den Rechner am Eingabefeld, gib den Term ein und wähle `↵`. Wähle danach unten links „Ergebnis ins Eingabefeld übernehmen“. Wähle das Antwortfeld auf der Folie und klicke auf „Prüfen“. Mit der Tastatur erreichst du das Feld per Tab und übernimmst mit Enter.

Berechne den Wert des Terms.

$(7+5)\cdot 3=$ [[ 36 ]] @calculator.with(klammern,grundlagen)
**********
Berechne zuerst die Klammer. $(7+5)\cdot3=12\cdot3=36$.
**********

`@calculator.with(klammern,grundlagen)` öffnet das Grundrechenprofil mit Grundrechenarten, Brüchen und Klammern. `klammern` ist die Kennung dieser Aufgabe für ihren eigenen Rechenstand.

## Wissenschaftlich rechnen

`@calculator` öffnet den wissenschaftlichen Rechner. Dort stehen unter anderem Wurzeln, Potenzen und trigonometrische Funktionen zur Verfügung. Über die Anzeige kannst du das Ergebnisformat umstellen und frühere Rechnungen wieder aufrufen.

Berechne den Wert des Terms.

$\sqrt{81}-2^2=$ [[ 5 ]] @calculator
**********
Berechne die Wurzel und die Potenz vor der Subtraktion. $\sqrt{81}-2^2=9-4=5$.
**********

Platziere das jeweilige Makro direkt hinter dem LiaScript-Antwortfeld. Das Quiz prüft die übernommene Eingabe wie gewohnt.
