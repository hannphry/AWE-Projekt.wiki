# 2022-05-15:
- Es befinden sich ~4200 Bahnstationen in der eigenen Datenbank
- Die eigens-entwickelte NestJS API liefert zwei GETs: eine Bahnstation, alle Bahnstationen
- Des Weiteren können aus dem Backend auch die Deutsche Bahn APIs angesprochen werden, um z.B. die aktuellsten Daten in die MongoDB-Datenbank schieben zu können (z.B. fillStationData)
- In KW 20 werden hoffentlich die vier Themenblöcke eine grobe Struktur haben, mit Ideen der Umsetzung und Verwendung der DeutscheBahn-APIs

# 2022-05-26:
- Aufbau des Dashboards bis jetzt so geplant:
![Bild-3](https://user-images.githubusercontent.com/50337362/170417083-7d7ead3c-9e61-4d85-80c3-88e236d63aa4.jpg)

# 2022-05-30:
Was fehlt noch?
- Startseite: Darstellung der 4 Topics (Mini-Graph, Größeres Icon, Thema ersichtlicher, Positionierung des Textes)
- _Unsere Daten_ -Seite
- Farbmöglichkeiten der Graphen an Farbgebung anpassen
- Bahnhöfe: Graph 3 + 4 anderer Inhalt
- Topic-Übersicht: Darstellung Themenname, Hover-Animation für Graphen
- Graphen und Aufbau für: Strecken, Verzögerungen, Meldungen

Was haben wir bereits geschafft?
- Aussehen der Seite eines Themas
- Aufbau der Seite eines Themas
- Pastell-Farbverläufe und Schemata für Themen
- Kleine Animationen Optimierungen
- Bahnhöfe als Orientierung für die anderen Themen

# 2022-06-02:
Was steht alles neben dem aus 2022-05-30?
- Aufbau der Startseite
- Hinzufügen einer seitlichen Navigationsleiste
- Permanente Leiste bei Ansicht einzelner Themen
- Einblendbare Leiste als Burger-Menu auf der Startseite
- GUI ist ungefähr zu 90% erledigt (bei Problemen mit Datenverarbeitung, kann der Fokus von GUI genommen werden zur Zeitsparung)
- Weitere Datenstrukturen für z.B. Timetables folgen die nächsten Tage (Vergangenheitsdaten)