---
title: Patchnotes – 15.11.2026
description: Neue Tastatursteuerung, sichtbarer Quizfortschritt, frei wählbares Startinventar und stabilere eingebettete Templates.
---

- **lia-globalquiz:** Mit `@TasteNeu` lassen sich Tastenkürzel für den ganzen Kurs oder nur für eine einzelne Folie sperren und neu belegen. Eingabefelder, Quizze und andere bedienbare Elemente behalten dabei ihre benötigte Tastatursteuerung.

  ```text
  @TasteNeu(Pfeiltasten=sperren;lokal)
  @TasteNeu(Leertaste=naechsteFolie;lokal)
  ```

- **lia-loot:** Das neue Highscore-Schild zeigt den Fortschritt bei allen bewertbaren LiaScript-Quizzen. Der zusätzliche Perk `HighscoreWert` blendet den aktuellen Punktestand ein.

  ```text
  @HighscoreInfo
  @Perk(HighscoreWert)
  ```

- **lia-loot:** Dauerhafte Items können mit `startinventar` bereits beim Kursstart freigeschaltet werden. Das funktioniert unter anderem mit Werkzeugen, Schlüsseln, Puzzleteilen, der Katze, der Atlaskarte, dem Highscore-Schild und Perks.

  ```text
  @HighscoreInfo(startinventar)
  @Perk(HighscoreWert; startinventar)
  @Lupe(startinventar)
  @Schluessel(rot; startinventar)
  ```

- **lia-coordinate:** Koordinatensysteme lassen sich nun auch höher als das Browserfenster ziehen und bleiben über die Seite scrollbar. Beschriftungen von Funktionsgraphen werden an den Darstellungsrändern zuverlässiger platziert. Außerdem stellt „Anfangszustand wiederherstellen“ Funktionsgraphen, Funktionsscharen und ihre Ausgangsparameter sauber wieder her.

- **lia-annotation / lia-canvas-ocr / lia-coordinate / lia-orthography:** Die Templates starten zuverlässiger in eingebetteten Kursen und Vorschauen, auch wenn Kurs und umgebende Seite von unterschiedlichen Webadressen geladen werden. `lia-coordinate` übernimmt dabei wieder korrekt das erreichbare Farbschema.
