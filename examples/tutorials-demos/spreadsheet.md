<!--
author: SchulLia
version: 0.0.1
language: de
mode: Slides
comment: Tabellen bearbeiten, Zellformeln ausprobieren und zwei Arten von Tabellenquiz lösen.
tags: Tabellenkalkulation, Mathematik, Zellbezüge, Tutorial
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/main/README.md
import: https://raw.githubusercontent.com/LiaTemplates/SpreadSheet/aa1a67816959746d50e3b0309631aea09ae1d050/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-resetter/9a9fa67d41fc3eb7c464a86c124eabcc2204439f/README.md
-->

# Tabellenkalkulation

Mit `@spreadsheet` bindest du ein bearbeitbares Tabellenblatt ein. `worksheets` enthält die Arbeitsblätter. Jede Zeile in `data` liefert die Werte einer Tabellenzeile.

In Spalte D wird die jeweilige Menge mit dem Stückpreis multipliziert. Trage in D4 `=SUMME(D1:D3)` ein. Gib zuerst `=su` ein, um die Formelhilfe zu öffnen. Wähle dann `SUMME` und markiere den Zellbereich D1 bis D3.

Ändere anschließend die Menge der Hefte in B1 von 3 auf 4. Beobachte, wie sich der Zeilenpreis von 6 auf 8 Euro und die Gesamtsumme von 17 auf 19 Euro ändern.

```json @spreadsheet
{
  "formulaLocale": "de-DE",
  "worksheets": [{
    "worksheetName": "Materialliste",
    "data": [
      ["Hefte", 3, 2, "=B1*C1"],
      ["Mappen", 2, 4, "=B2*C2"],
      ["Stifte", 1, 3, "=B3*C3"],
      ["Summe", "", "", ""]
    ],
    "columns": [
      { "type": "text", "title": "Artikel", "width": 90 },
      { "type": "numeric", "title": "Menge", "width": 65 },
      { "type": "numeric", "title": "Preis (€)", "width": 75 },
      { "type": "numeric", "title": "Gesamt (€)", "width": 90 }
    ]
  }]
}
```

Bearbeitete Zellwerte und Zellformeln bleiben beim Neuladen im selben Browserprofil erhalten. Mit `"localPersistence": false` auf Ebene der Arbeitsmappe bleiben sie auf die laufende Sitzung beschränkt.

## Zahlenfolge im Tabellenquiz

Berechne die nächsten drei Glieder der Zahlenfolge, indem du **3** dreimal verdoppelst. Trage alle vier Zahlen in direkt benachbarte Zellen einer Zeile oder Spalte ein und wähle „Prüfen“.

```json @spreadsheet.quiz
{
  "sequence": [3, 6, 12, 24],
  "worksheets": [{ "minDimensions": [5, 5] }]
}
```
**********
Verdopple zuerst 3 zu 6, dann 6 zu 12 und schließlich 12 zu 24. Die Folge lautet 3, 6, 12, 24.
**********

`@spreadsheet.quiz` erzeugt den Prüfknopf. `sequence` gibt die gesuchte Folge vor. Du kannst sie zum Beispiel von A1 bis D1 oder von A4 bis A1 eintragen.

## Bestimmte Zellen prüfen

Multipliziere für jede freie Zelle den Wert am linken Rand mit dem Wert oben in ihrer Spalte. Gib in B2 `=B$1*$A2` ein und ziehe die Zellformel nach rechts und unten. Wähle anschließend „Prüfen“.

```json @spreadsheet.quiz.table(produktraster)
{
  "worksheets": [{
    "data": [["", 3, 5], [2], [4]],
    "readOnly": ["A1:C1", "A2:A3"],
    "answers": { "B2:C3": [[6, 10], [12, 20]] }
  }]
}
```

<!-- data-show-partial-solution data-hint-button="1" data-solution-button="2" -->
[[!]]
[[?]] In B2 werden 3 und 2 multipliziert. Das Dollarzeichen fixiert in `B$1` die Zeile 1 und in `$A2` die Spalte A.
@spreadsheet.quiz.check(produktraster)
**********
In der zweiten Zeile stehen 6 und 10, in der dritten 12 und 20.
**********

@resetter.spreadsheet(produktraster)

`answers` ordnet die erwarteten Ergebnisse einem Zellbereich zu. Die Prüfung vergleicht die angezeigten Werte. `readOnly` schützt die Vorgaben. Die ID `produktraster` verknüpft Tabelle, Prüfung und Reset. `data-show-partial-solution` markiert richtige und falsche Einträge nach dem Prüfen.
