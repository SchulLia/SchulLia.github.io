<!--
author: Name
version: 0.0.2
language: de
comment: Lernstand aus zwei Aufgaben erfassen und passende Lernangebote anzeigen.
tags: Mathematik, Klasse 5, Lernpfad, Tutorial
lernpfad-level: Einsteiger
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-resetter/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-freeze-v2/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-mathpath/406afefe7c425ca0d982b2311f27948343deb44b/README.md
-->

# Lernstand erfassen

> **Was passiert hier?** Die beiden Aufgaben liefern Themen, Punktwerte und Bearbeitungsstände. `@MathePfad` wertet diese Angaben aus und zeigt auf der letzten Folie passende Angebote zum Wiederholen, Üben und Vertiefen an.

## Aufgabe 1: Brüche

Berechne: Ein Halb plus ein Halb ergibt [[1]].
[[?]] @Explain

**********
Ein Halb plus ein Halb ergibt ein Ganzes.
**********

@resetter

@ADetails(`1=BE;Bruchrechnung`)

## Aufgabe 2: Längeneinheiten

Gib an: Ein Meter entspricht [[100]] Zentimetern.
[[?]] @Explain

**********
Ein Meter entspricht 100 Zentimetern.
**********

@resetter

@ADetails(`1=BE;Einheiten`)

# Dein MathePfad

> **Was passiert hier?** Öffne diese Folie nach den beiden Aufgaben. `@MathePfad` liest den aktuellen Lernstand und zeigt drei Lernangebote. Wähle ein Thema und öffne den passenden Kurs mit vier Aufgaben.

@MathePfad
