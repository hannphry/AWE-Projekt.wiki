# 2022-06-02:
Hannes und Hendrik:
- Fehlermeldungen wegen der Google Charts
- npm i angular-google-charts

Ersten Überlegungen:
- Thema: routes => localhost:3000/routes
- Alle bekommen mit /routes/
- Eine bekommen (später DropDown im Frontend) über evaNumbers /routes/800001

Anwendungsfall 1:
1. Einen Bahnhof auswählen (nur Hauptbahnhöfe?)
2. Mit ID des Bahnhofs die Arrivals angucken
controller: routes/{id}
service: DB-API Call mit der id
Ergebnis von der API:
![image](https://user-images.githubusercontent.com/50337362/171593623-831502d7-322d-4eb9-a567-92055675325d.png)
- Alles rausfiltern, was doppelt ist
- Anzeigenamen der Origin & detailsId
- Was ist, wenn z.B. aus Frankfurt 3 Züge kommen, aber ganz andere Stationen angefahren werden? Später nochmal gucken => Vorerst werden Dopplungen rausgenommen
![image](https://user-images.githubusercontent.com/50337362/171598029-d805a493-04a2-43f0-bdb5-a3cd78cf1f9b.png)

- Eine Strecke auswählen
3. Mit ID einer Fahrt aus den Arrivals die gesamte Strecke anschauen



- Große Schwierigkeit: Daten der DB-API bearbeiten und filtern, dann das bearbeitete dem frontend zurückgeben
![image](https://user-images.githubusercontent.com/50337362/171675593-32b26859-ec80-4f48-a74f-0799179ae4a4.png)
