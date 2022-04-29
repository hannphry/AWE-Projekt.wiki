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
# 03 Fahrplan
von Hendrik
## Informationen

## Beispielcalls

### Location

Get information about locations matching the given name or name fragment
curl -X GET --header "Accept: application/json" --header "Authorization: Bearer a001ff8eb0c4961ecdd871b73d9a6a1a" "https://api.deutschebahn.com/fahrplan-plus/v1/location/M%C3%BCnster"
liefert Informationen zum übergebenen Suchstring

{
  "locations": [
    {
      "name": "string",  // Name der Station
      "lon": 0,		     // Längengrad	
      "lat": 0,			 // Breitengrad
      "id": "string"	 // eindeutige Id
    }
  ]
}

{
    "name": "Münster(Westf)Hbf",
    "lon": 7.635716,
    "lat": 51.956563,
    "id": 8000263
}


### arrivalBoard

liefert zu einer übergebenen location-Id und Datum die Ankunftszeiten
curl -X GET --header "Accept: application/json" --header "Authorization: Bearer a001ff8eb0c4961ecdd871b73d9a6a1a" "https://api.deutschebahn.com/fahrplan-plus/v1/arrivalBoard/8000263?date=2022-04-29"
{
  "boards": [
    {
      "name": "string",			// Name des Zugs
      "type": "string",			// Zugtyp
      "boardId": "string",		// enspricht der location-Id
      "stopId": "string",		// enspricht der location-Id
      "dateTime": "string",		// Datumsparameter
      "origin": "string",		// Abfahrtbahnhof
      "track": "string",		// Gleis der Ankunft
      "detailsId": "string"		// Id für journeyDetails ->
    }
  ]
}

{
    "name": "ICE 920",
    "type": "ICE",
    "boardId": 8000263,
    "stopId": 8000263,
    "stopName": "Münster&#x0028;Westf&#x0029;Hbf",
    "dateTime": "2022-04-29T04:13",
    "origin": "Frankfurt&#x0028;Main&#x0029;Hbf",
    "track": "3",
    "detailsId": "362538%2F124564%2F162702%2F39495%2F80%3fstation_evaId%3D8000263"
  }

### deparatureBoard

liefert zu einer übergebenen location-Id und Datum die Abfahrtszeiten
curl -X GET --header "Accept: application/json" --header "Authorization: Bearer a001ff8eb0c4961ecdd871b73d9a6a1a" "https://api.deutschebahn.com/fahrplan-plus/v1/departureBoard/8000263?date=2022-04-29"
{
  "boards": [
    {
      "name": "string",
      "type": "string",
      "boardId": "string",
      "stopId": "string",
      "dateTime": "string",			// enthält die genaue Uhrzeit der Abfahrt
      "origin": "string",			// Name des Bahnhofs der übergebenen Id
      "track": "string",			// Abfahrtsgleis
      "detailsId": "string"			// Id für journeyDetails ->
    }
  ]
}

{
    "name": "IC 2208",
    "type": "IC",
    "boardId": 8000263,
    "stopId": 8000263,
    "stopName": "Münster&#x0028;Westf&#x0029;Hbf",
    "dateTime": "2022-04-29T07:29",
    "track": "12",
    "detailsId": "757515%2F254112%2F941210%2F218100%2F80%3fstation_evaId%3D8000263"
}


### journeyDetails

liefert zu einer übergebenen detailsId den Fahrplan des Zuges
curl -X GET --header "Accept: application/json" --header "Authorization: Bearer a001ff8eb0c4961ecdd871b73d9a6a1a" "https://api.deutschebahn.com/fahrplan-plus/v1/journeyDetails/99645%252F38380%252F585290%252F259430%252F80%253fstation_evaId%253D8000263"
{
  "train_locs": [
    {
      "stopId": "string",
      "stopName": "string",
      "lat": 0,
      "lon": 0,
      "arrTime": "string",
      "depTime": "string",
      "train": "string",
      "type": "string",
      "operator": "string"
    }
  ]
}

 // Beispiel eines Stopps:
 {
    "stopId": 8002553,
    "stopName": "Hamburg-Altona",
    "lat": "53.552697",
    "lon": "9.935175",
    "depTime": "06:29",
    "train": "EC 9",
    "type": "EC",
    "operator": "DB",
    "notes": [
      {
        "key": "PF",
        "priority": "200",
        "text": "Please wear an FFP2 mask. You are legally required to do so"
      },
      {
        "key": "3G",
        "priority": "205",
        "text": "Nationwide «3G» rule applies on trains: valid proof must be presented"
      },
      {
        "key": "G ",
        "priority": "260",
        "text": "Number of bicycles conveyed limited"
      },
      {
        "key": "FR",
        "priority": "260",
        "text": "Bicycles conveyed - subject to reservation"
      },
      {
        "key": "BR",
        "priority": "450",
        "text": "Bordrestaurant"
      }
    ]
  }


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