Dokumentation aller APIs

https://developer.deutschebahn.com/store/apis/list?page=1

# Fahrplan 
## Zusammenfassung
## Beispiel-Calls
### Kategorien
### Schwerigikeiten

# API 02
## Beispiel-Calls
### Kategorien
### Schwerigikeiten
## Tests

# 04 Timetables
von Hannes
## Informationen
* 20 calls pro Minute erlaubt
* Token kann mitbenutzt werden
* Link für Stationsdaten der Deutschen Bahn (unabhängig von den APIs): https://data.deutschebahn.com/dataset/data-stationsdaten.html
* API antwortet höchst wahrscheinlich nur in XML-Format

## Beispielcalls
### Stationen
Informationen zu den Stationen (bls = Berlin Hauptbahnhof)
https://api.deutschebahn.com/timetables/v1/station/bls
![image](https://user-images.githubusercontent.com/50337362/165889990-97bd1318-c9c2-4bc8-985c-99cc19f61c55.png)

### Plan
Returns a Timetable object (see Timetable) that contains planned data for the specified station (evaNo) within the hourly time slice given by date (format YYMMDD) and hour (format HH). The data includes stops for all trips that arrive or depart within that slice. There is a small overlap between slices since some trips arrive in one slice and depart in another.

Planned data does never contain messages. On event level, planned data contains the 'plannned' attributes pt, pp, ps and ppth while the 'changed' attributes ct, cp, cs and cpth are absent.

Planned data is generated many hours in advance and is static, i.e. it does never change. It should be cached by web caches.public interface allows access to information about a station.
https://api.deutschebahn.com/timetables/v1/plan/8011160/220429/08
![image](https://user-images.githubusercontent.com/50337362/165890389-2ff3a212-5771-4aeb-afd4-76a486303d1e.png)


### Full Changes (fchg)
Returns a Timetable object (see Timetable) that contains all known changes for the station given by evaNo.

The data includes all known changes from now on until ndefinitely into the future. Once changes become obsolete (because their trip departs from the station) they are removed from this resource.

Changes may include messages. On event level, they usually contain one or more of the 'changed' attributes ct, cp, cs or cpth. Changes may also include 'planned' attributes if there is no associated planned data for the change (e.g. an unplanned stop or trip).

Full changes are updated every 30s and should be cached for that period by web caches.
https://api.deutschebahn.com/timetables/v1/fchg/8011160
![image](https://user-images.githubusercontent.com/50337362/165889947-1f281d88-0360-49cf-8c5f-d5e325a043a0.png)

### Recent Changes (rchg)
Returns a Timetable object (see Timetable) that contains all recent changes for the station given by evaNo. Recent changes are always a subset of the full changes. They may equal full changes but are typically much smaller. Data includes only those changes that became known within the last 2 minutes.

A client that updates its state in intervals of less than 2 minutes should load full changes initially and then proceed to periodically load only the recent changes in order to save bandwidth.

Recent changes are updated every 30s as well and should be cached for that period by web caches.
https://api.deutschebahn.com/timetables/v1/rchg/8011160
![image](https://user-images.githubusercontent.com/50337362/165890189-7605ef96-8ca2-4a98-a991-07f0b0978b01.png)

# 05 StaDa Station Daten