# KI-Cases am HPI

Übersichtsseite zum KI-Kompass am HPI: 201 anonyme Karten aus den Grundlagenlaboren (Cases und Aufgaben), fünf Anleitungen, zwei Skills und die Arbeitsblätter aus dem Transferlabor.

## Inhalt

- `index.html`: die Seite, alles in einer Datei
- `dl/`: die PDFs, die die Seite zum Speichern anbietet (Anleitungen 1 bis 5, „Wenn die Anbindung fehlt“, Arbeitsblatt A3 „KI & meine Arbeit“, Anleitung A4 „Einmal einrichten, immer wieder nutzen“)

## Veröffentlichen mit GitHub Pages

1. Neues Repository anlegen und beide Teile hochladen: `index.html` und den Ordner `dl` mit allen PDFs.
2. Unter **Settings → Pages** als Quelle „Deploy from a branch“ wählen, Branch `main`, Ordner `/ (root)`.
3. Nach ein bis zwei Minuten ist die Seite unter `https://<konto>.github.io/<repository>/` erreichbar.

Direktlinks zu einzelnen Bereichen: `#landkarte`, `#anleitungen`, `#transferlabor`, `#selber-bauen`, `#lesehilfe`.

Hinweis: Eine Seite über GitHub Pages ist in der Regel öffentlich im Internet abrufbar, auch wenn das Repository privat ist (außer bei GitHub Enterprise mit privaten Pages). Die Karten sind anonym, beschreiben aber interne Arbeitsabläufe am HPI.

Schriften kommen von Google Fonts, die ZIP-Erstellung für die Skills nutzt JSZip von cdnjs. Ohne Internet funktioniert die Seite, nur die Skills lassen sich dann nicht als ZIP speichern (SKILL.md kopieren geht weiterhin).

Stand: Dezember 2026
