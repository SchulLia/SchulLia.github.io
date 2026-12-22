<!--
author: SchulLia
version: 0.0.1
language: de
mode: Slides
comment: Wendekarten und native LiaScript-Quizze in einem Karteikartenstapel kombinieren.
tags: Karteikarten, Flashcards, Bruchrechnung, Tutorial
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-flashcards/7f7a72f35ceabfd6f53c2d551b92a37cfab6a19e/README.md
-->

# Karteikarten

Bei Wendekarten kannst du die Antwort mit „Umdrehen“ aufdecken und selbst einschätzen, wie sicher du bist. Beantworte Karten mit Eingabefeld oder Auswahl zuerst mit „Prüfen“. Karten, die du überspringst oder noch nicht sicher beherrschst, kommen im nächsten Durchgang wieder.

```` @BeginStapel(brueche, Bruchrechnung wiederholen)

@BeginKarte(nenner)

Was gibt der Nenner eines Bruchs an?

@MitteKarte

Der Nenner gibt an, in wie viele gleich große Teile ein Ganzes geteilt wird. Bei $\frac{3}{8}$ sind es acht Teile.

@EndKarte

@BeginKarte(erweitern)

Erweitere $\frac{2}{3}$ mit 4. Wie lautet der neue Nenner?

[[12]]

@MitteKarte

Multipliziere Zähler und Nenner mit 4. So erhältst du $\frac{8}{12}$.

@EndKarte

@BeginKarte(kuerzen)

Welcher Bruch ist gleich groß wie $\frac{6}{10}$?

[( )] $\frac{2}{5}$
[(X)] $\frac{3}{5}$
[( )] $\frac{3}{10}$

@MitteKarte

Zähler und Nenner lassen sich durch 2 teilen. Das ergibt $\frac{3}{5}$.

@EndKarte

@EndStapel
````

## Eigene Karten schreiben

1. Setze `@BeginStapel(stapel-id, Titel)` hinter vier öffnende Backticks und `@EndStapel` vor die vier schließenden Backticks.
2. Beginne jede Karte mit `@BeginKarte(karten-id)`. Schreibe die Frage und bei Bedarf ein LiaScript-Quiz auf die Vorderseite.
3. Setze `@MitteKarte` vor die Rückseite und `@EndKarte` ans Ende der Karte.

Der Browser speichert den Lernstand pro Kursadresse und Stapel-ID. Verwende für jeden Stapel im Kurs und für jede Karte innerhalb ihres Stapels eine eigene ID. Mit „Lernstand zurücksetzen“ beginnst du den Stapel im selben Browser neu.
