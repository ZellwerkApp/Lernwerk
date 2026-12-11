# Lernwerk

Übersicht für Eltern: Hausaufgaben, Themen/Lernbereiche und Lerntheken pro Klasse und Fach.

- **Daten:** kommen aus einem im Web veröffentlichten Google Sheet (CSV). Link in `index.html` bei `SHEET_CSV_URL` eintragen.
- **Vorlage:** `vorlage/Lernwerk-Vorlage.xlsx` in Google Drive hochladen und als Google Sheet öffnen.
- **Material:** Dateien in den Ordner `material/` hochladen, im Sheet nur den Dateinamen eintragen.
- **Eintragen in der App:** unten auf „Lehrkraft“ tippen, GitHub-Schlüssel einrichten. Danach erscheint der goldene ＋-Knopf für Hausaufgaben, Themen, Lerntheken (mit Datei-Upload bis 20 MB oder Links) und Termine. Gespeichert wird in `eintraege.json`, `kalender.json` und `material/`.
- **Teste dich:** Quizfragen pro Bereich stehen in `quiz.json` (Schlüssel = ID des Eintrags aus `eintraege.json`). Bei `a` ist die erste Antwort die richtige, die App mischt. Bei `t` wird eine Antwort eingetippt.
- **Klassenarbeiten:** über ＋ → Klassenarbeit. Termin, Themen (verlinkt), Checkliste und Material. Erscheinen automatisch im Kalender und in der Übersicht.
- **Überkategorien:** beim Eintragen eines Themas „Überkategorie“ ausfüllen (z. B. Simple past). Themen mit gleicher Kategorie werden im Reiter Themen zu einem aufklappbaren Ordner zusammengefasst.
- **Vokabeln:** Thema mit Kategorie „Vokabeln“ anlegen, in der Beschreibung eine Vokabel pro Zeile: `englisch = deutsch`. Der Trainer (Karteikarten, Schreiben, Liste) erscheint automatisch.
- **Glossar NaWi:** `material/nawi/Glossar.html` (Begriffe aus den Glossaren der interaktiven Seiten + Gliedmaßen, Blut, Zucker).
- **Ankündigungen:** auf der Startseite ＋ (oder „Neue Ankündigung“) → Titel, Text, optional „wichtig“ und „Anzeigen bis“.
- **Aktuell:** im Reiter Themen ein Thema aufklappen → „☆ Als aktuelles Thema zeigen“. Es erscheint dann im Reiter Aktuell und in der Übersicht.
- **Kalender:** unten auf „Lehrkraft“ tippen, GitHub-Schlüssel einrichten, dann im Reiter Kalender Termine eintragen (gespeichert in `kalender.json`).
- **Link für Eltern:** `https://zellwerkapp.github.io/Lernwerk/`

Keine Schülernamen, Noten oder Fehlzeiten eintragen – alles ist öffentlich lesbar.
