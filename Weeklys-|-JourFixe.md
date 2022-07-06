# 2022-04-28:

Ersten Überlegungen angucken, mögliche first steps

13 APIs aufteilen auf uns. 
- APIS angucken, kategorisieren und 


Wie handeln wir Aufgaben?


# 2022-04-29:
* Bahnhofs-Ranking anhand von Durchschnitts-Verzögerungsdaten
* Station der Woche

Kruse Ideen:
* Streckenbezogene Auswertungen
* Wie viele Leute sind in einem Bahnhof zu welchen Zeiten?
* Evakuierungspläne bei Brand zu verschiedenen Uhrzeiten und Personenanzahlen
* Probleme, Lessons Learned usw. mitschreiben

Lessons Learned:
* Ersten Tests mit dem Backend
* Bahnhof Interface erstellt
* NestJS Laufzeitumgebung läuft bei allen Projektteilnehmern
* Einige APIs konnten herausgefiltert, oder näher untersucht werden

# 2022-05-05:
* Plan zu heute: APIs angucken (vielversprechende rausnehmen, rausfiltern) / NestJS und Angular Tutorial
* Technische Rückfragen aus Tutorial
* API-Calls aus dem Backend (um Daten in richtige Struktur zu bringen) angucken:
<img width="732" alt="image" src="https://user-images.githubusercontent.com/50337362/167000149-93afe746-0566-4644-8ec5-08c017122de3.png">
<img width="153" alt="image" src="https://user-images.githubusercontent.com/50337362/167000252-0477b1b3-cdba-4c37-9043-f138019676cc.png">

***

* Wie viele aller Bahnhöfe haben WLAN, Fahrradstellplätze
* Filterknopf: Welche Bahnhöfe haben Behindertengerechte Eingänge?
* Automatisierte / Terminierte Abfragen
* Erste Ideen für Charts darstellen über Angular-Google-Charts:
<img width="821" alt="image" src="https://user-images.githubusercontent.com/50337362/166998896-94421bb4-f857-4397-8e8c-94a9dfa178f2.png">
<img width="456" alt="image" src="https://user-images.githubusercontent.com/50337362/167000551-199dcff8-b440-44bd-a66e-5caa7cc0bd1f.png">
<img width="366" alt="image" src="https://user-images.githubusercontent.com/50337362/167000712-8303accd-163b-47b6-b7b5-556d38322b3b.png">

***
Plan morgen:
* Ausschlafen
* Datenbank aufsetzen
* Ideen für Datenstrukturen sammeln, welche Themenblöcke
* Erste Daten in die Datenbank schreiben

# 2022-05-06:
* Add current IP-Adress to List Entry
* Neuen User für DB-Verbindung hinzufügen
* 'mongoose' installieren => npm i mongoose
* Bahnhof-Schema festlegen
* npm i @nestjs/mongoose
* Vielleicht Schienen zeichnen und nennen mit Ideen, die wir hatten, aber nix geworden sind
* Erstes Station-Schemata erstellt, und aus den StaDa 1000 Einträge in die Datenbank geschrieben


# 2022-05-11:
* https://www.spiegel.de/auto/deutsche-bahn-zuege-immer-oefter-verspaetet-a-482fe9c9-fd24-4d31-9c54-f73c76f07b76

Unbedingt auf die Themen einigen:
1. **Auswertungen** der Bahnhöfe | Stations (Preisklassen, behindertengerecht, Parkplätze, Fahrradparkplätze, ÖPNV-Anschluss, Wieviele Stationen sind in welchen Bundesländern?) Hannes
2. **Aktuelle Meldungen** | OpenData ÖPNV (Stichworte suchen: Wörter (Gefahr, Verspätung, Bauarbeiten), Anzahl Meldungen zu Tageszeitpunkten, Welche Linie hat die meisten Störungen, Wann werden meisten Meldungen ungültig?) Thorben
3. **Verspätungen** | Timetables (Welche Linie, bzw. welcher Bahnhof hat die meisten Verspätungen an welchem Wochentag, Wieviele sind unter 5, 10 ,30,60 min?, Irgendwas mit der Category?) MaxDerLachs
4. **Streckeninteraktionen** (Länge von ICE, Regio usw. Bahnen ermitteln, Wieviele Strecken kreuzen die Berlin-Ost Haltestelle?, Wie oft hält man auf einer Strecke?) Hendrik


# 2022-05-18:
> Hendrik: Streckeninteraktionen
- Mögliche Datensätze: Bahnübergänge (Interpretationsschwierigkeiten von einigen Metadaten), Streckenkurzbezeichnung konnte nicht mit Fahrplan-API verbunden werden, noch einige Schwierigkeiten
- Fahrplan API: Arrivals, Departures, JourneyDetails am interessantesten

Schwierigkeiten: 
* Entfernung zwischen Bahnhöfen
* Vernünftige, nutzbare Datentypen entwickeln => mögliche Aufgabe für's Plenum

Ideen: 
* Google Timeline nutzen
* Einen Bahnhof auswählen: Wie komme ich in x-Stationen wo hin? Ausschließen der Stationen
* Umstiegsmöglichkeiten einer Stations (auf Gleis 3 ginge es dahin, auf Gleis 14 dahin usw.)
* Streckenlänge pro Bundesland
* Welche Züge fahren von welchem Bahnhof ab (IC, ICE, usw.)
* Abbildung einer Strecke durch Kartenmarkierungen
* Welcher Zug kommt, welcher fährt

> Thorben: Aktuelle Meldungen
- Unterschieden zwischen verschiedenen Types (Priorität, Beeinflusst Fahrplan, welche Meldung (Bauarbeiten, Verspätungen, usw.), Subtitle und Subject ganz interessant, concerned Lines vielleicht)

Ideen:
* Oben eine Leiste von Zahlen, rechts zwei Charts, link News-Slider
* Aktuelle Nachrichten
* Wieviele Störungen gibt es aktuell
* Prioritätsaufteilung zwischen Balken- und Tortendiagramm
* Durchschnittliche Dauer einer Verspätung bzw. Meldung
* Wie viele Störungen betreffen den Fahrplan

Problem: Welche ChartTypes können auf welche Google Charts angewendet werden

> Hannes: Auswertungen der Bahnhöfe
- Verschiedenen Kategorien (Preisklassen, behinderterngerecht, Parkplätze, Fahrradparkplätze,...)
- Schwierigkeiten die Daten in Klassen aufzuteilen (Preisklassen hat gut funktioniert) -> immer nur boolean ist schlecht im Diagramm abzubilden
- 4197 Bahnhöfe in der DB
- Klassierung der Bahnhöfe in Bundesländer
- Bereits erste Daten programmatisch in Charts dargestellt

Erste Visualisierungsidee:
* Zusammenhang zwischen Anzahl an Stationen pro Bundesland und ÖPNV-Anschlüssen an den Stationen
* Preisklassen und Taxi-Ranks und 24/7 Service
* Taxi Ranks vs Mietautos Klassierung nach type (z.B. Knotenbahnhof) (vielleicht nach Fotos von Typen suchen, dann Schnee finden und überleitung zu Klimaschutz und Fahrradfahren)
* Parkplätze und Fahrradparkplätze (im Zusammenhang mit stationManagement, oder anderen Attributen)
* Behindertengerechte Stationen, lässt sich ein Muster erkennen? Vielleicht Statistiken mit Bundesland vergleichen, Anzahl Personen, die was benötigen vs. was es gibt

* Datenbankummünzung muss nicht zwingend erfüllt sein, wir können aus dem Backend auch direkt eine API anzapfen

* Bereits erste Implementierung der Google Charts mit Verbindung zum Backend
* Aufbau der ersten Startseite mit Absprung zu den verschiedenen Dashboard-Bereichen


# 2022-05-25:
* Ausgefallen, weil mehr Zeit für Fortschritt mit den Daten benötigt wird (+ Feiertag)

# 2022-06-01:
Thorben:
* Route funktioniert und es wird eine neue Collection in der DB angelegt, aber die Datenbank wird noch nicht gefüllt.
* verschiedene Konsolenausgaben zeigen, dass es wahrscheinlich an der Art und Weise der Http-Request liegt.
* Hier müssen evtl. noch weiter Parameter separat übergeben werden oder die URL der API muss umcodiert werden.
* Fehlerbehebung bis Freitag zum nächsten Vorlesungstermin.

Hendrik:
* Muss leider einige Graphen aussortieren, für die eine Kreditkarte benötigt wird (aufgrund von Kommunikation mit Google-API)
* 02.06.2022 weiterer Termin, gucken sich im Detail die Attribute der API an, um Datenkonzept zu entwickeln

Max:
* An verschiedenen API-Calls der timetables-API gearbeitet
* Schwierigkeit: Format ist XML - kein JSON => wie in TypeScript damit arbeiten?

Hannes:
* Pusht am 02.06. nochmal den aktuellsten Stand im frontend und backend
* GUI verfeinert und verbessert (siehe Aktueller Stand 2022-05-26)
* Weiter Seiten im Dashboard anzeigen (Unsere Daten, unsere APIs, unser Wiki, usw.)
* Burger Menu auf der Startseite
* Auf Themenseiten seitliche Navigationsleiste
* Viele Kleinigkeiten gefixt was css angeht, um zukünftige Probleme, bei Bearbeitung von Themen zu vermeiden

Weitere Ideen für unser WIKI:
> Wie wurde welches Thema angegangen? (Graphen, APIs, Darstellung, Besonderheiten) => Einzel-Dokumentationen
> Farbgebung anpassen, damit auf weiße Schrift gesetzt werden kann


Challenge 1:
- Max' XML-API in ein JSON-Format bringen
- npm i fast-xml-parser


# 2022-06-09:
Meeting mit Kruse:

Hannes nimmt von Mallorca aus teil

Ansätze
Vorgehensweisen
Was war nervig / Herausforderungen:
- Anzahl Aufrufe pro Tag
- Schwierigkeiten mit Vergangenheitsdaten
- Restriktionen

Korrelation Anzahl offener Stellen & Verspätungen, Baustellen, leere Waggons


# 2022-06-15:
JourFixe Hendrik und Hannes

Thorben ist im Urlaub

Vorstellung announcements im backend:
- interface für eine Störungsmeldung steht
- API-Call funktioniert
- Bereinigung der DB-Daten findet statt
- Schreiben der bereinigten DB-API-Daten in die Datenbank

# 2022-06-22:

Hendrik:
- Drop-Down mit Bahnhofsauswahl funktioniert
- Ersten beiden Grafiken werden abhängig von der Drop-Down Auswahl neu geladen und angezeigt
- Verlaufschart für Stationen die ab bestimmten Bahnhof angefahren werden können
- Departure Board einer Station soll angezeigt werden (abhängig von der Stations ID)
- möchte noch Date-Picker einbauen -> funktioniert noch nicht
- weitere Überlegungen zu fehlenden Grafen stehen noch an
![image](https://user-images.githubusercontent.com/50337362/175096496-5ad2b713-72c1-4af0-ade1-b149b1284393.png)
- Erste Grafik kann dargestellt werden
- Technischer Fortschritt wurde gemacht
- Anzeige des DepartureBoards einer Station, StationId und Datum (Daten aus DropDownListe 1 und DatePicker)

- Suche: /location/[Suchbegriff]: Einfach mit Suchbegriff ansprechen und dann direkt im Frontend die ersten 5 Treffer anzeigen
Ablauf: 
<img width="911" alt="image" src="https://user-images.githubusercontent.com/50337362/175100967-ea7ef211-f94a-493d-bf06-cc759e3220df.png">


Thorben:
- Fehlerbehebungen im Backend
- Nächste Schritte: Frontend entwickeln, Graphen raussuchen
- Frage: Was mit den undefined concernedLines machen?
- Möglichkeiten: DropDown
- Ziel: Bis nächstes Week-Up oder nächste Vorlesung ersten Schub umsetzen und somit die ersten 3 Graphen aber anbieten.
- Befürchtung: Datengrundlage zu dünn

Hannes:
- Genereller Aufbau der einzelnen Seiten wurde geändert
- Platz wurde geschaffen für DropDowns, DatePicker und Eingabefelder über den Graphen für z.B. Streckeninteraktionen oder die Aktuellen Meldungen
![image](https://user-images.githubusercontent.com/50337362/175107904-1879620c-b8f1-42c5-9306-b9fec54527fc.png)
- Außerdem wurden die Farbgebungen angepasst:
![image](https://user-images.githubusercontent.com/50337362/175107927-9aec1fb9-4530-43b2-bd88-d29b964a652e.png)

Max: 
- Ausfall weil Krank

Fazit: GitHub und Branches und Merges sind komisch und wir verstehen's nicht

# 2022-06-29:

Thorben:
- 3 Graphen stehen
- Oben links: Wieviele der Meldungen beeinflussen den Fahrplan? Bei neuem Datensatz vielleicht andere Werte
- Kennzahlen:
- Wie viele der Meldungen mit Bauarbeiten zu tun haben
- Wie viele der Meldungen sehr hohe Priorität haben
- Oben rechts: Darstellung aller Meldungen (möglichen Filter noch auf Daten anwenden, um weniger zu haben)
- Unten rechts: Dauer der Meldungen in Monaten (Gruppieren der Dauer der Meldungen)
- Vierter Graph kann noch erledigt werden
- DropDowns zur Zeit noch keine Idee für

- Die Kennzahlen links sollen eigentlich mit den Graphen verbunden sein => noch anpassen
- Farben der Kennzahlen zu den Graphen passend machen

Hendrik:
- Abfahrtstabelle hängt mit zwei API-Calls zusammen
- Graph noch etwas leer für Hendrik (hängt mit erster Grafik zusammen)
- Zur Zeit noch in der Tabelle ein Asynchronitäts-Problem
- Css noch etwas unzufriedenstellend
- Bahnhofsauswahl: Icon und Placeholder noch mit rein nehmen
- Bis jetzt guten Fortschritt gemacht, eine Grafik fehlt noch

Hannes:
- hat einer Hoverfunktion für die Kennzahlen und Graphen eingebaut
- hat seine Graphen verschönert und farblich angepasst
- hat seine Kennzahlen verschönert
- Unterstützung auf Hendriks Seite, da der asynchron Daten abrufen will => funktioniert bisher nur teilweise
- Feinschliff an allen Graphen

# 2022-07-06:

- Anpassungen Infotexte zu Kennzahlen
- Design- und Farbanpassungen
- letzte Durchsprache Präsentation
- Aufteilung Präsentationsfolien
- groben Fahrplan für die Live-Demo besprochen