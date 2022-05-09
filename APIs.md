Dokumentation aller APIs

https://developer.deutschebahn.com/store/apis/list?page=1

# 01 Fahrplan
von Hendrik
## Informationen

## Beispielcalls

### Location

Get information about locations matching the given name or name fragment

curl -X GET --header "Accept: application/json" --header "Authorization: Bearer a001ff8eb0c4961ecdd871b73d9a6a1a" "https://api.deutschebahn.com/fahrplan-plus/v1/location/M%C3%BCnster"

liefert Informationen zum übergebenen Suchstring


![grafik](https://user-images.githubusercontent.com/83820765/165903051-1608e5a5-141f-43d7-b216-8050792eed73.png)

![grafik](https://user-images.githubusercontent.com/83820765/165903104-b23e2013-7691-4d6e-9e00-f5dadbf85ebf.png)


### arrivalBoard

liefert zu einer übergebenen location-Id und Datum die Ankunftszeiten
curl -X GET --header "Accept: application/json" --header "Authorization: Bearer a001ff8eb0c4961ecdd871b73d9a6a1a" "https://api.deutschebahn.com/fahrplan-plus/v1/arrivalBoard/8000263?date=2022-04-29"

![grafik](https://user-images.githubusercontent.com/83820765/165903213-15273740-6407-498d-9635-9bbb68fce3bc.png)


![grafik](https://user-images.githubusercontent.com/83820765/165903261-7853aac5-6dc4-43bf-91d3-1d7d84c5d66a.png)

### deparatureBoard

liefert zu einer übergebenen location-Id und Datum die Abfahrtszeiten
curl -X GET --header "Accept: application/json" --header "Authorization: Bearer a001ff8eb0c4961ecdd871b73d9a6a1a" "https://api.deutschebahn.com/fahrplan-plus/v1/departureBoard/8000263?date=2022-04-29"



![grafik](https://user-images.githubusercontent.com/83820765/165903329-87dd801a-9efd-4b36-8648-1a114f25e537.png)


![grafik](https://user-images.githubusercontent.com/83820765/165903375-5a6e7cbb-5851-4449-91a5-10cf8490f8d6.png)


### journeyDetails

liefert zu einer übergebenen detailsId den Fahrplan des Zuges

curl -X GET --header "Accept: application/json" --header "Authorization: Bearer a001ff8eb0c4961ecdd871b73d9a6a1a" "https://api.deutschebahn.com/fahrplan-plus/v1/journeyDetails/99645%252F38380%252F585290%252F259430%252F80%253fstation_evaId%253D8000263"

![grafik](https://user-images.githubusercontent.com/83820765/165903523-8faa5a04-707b-40a6-84ac-743755f15e41.png)


Beispiel eines Stopps:

![grafik](https://user-images.githubusercontent.com/83820765/165903462-ab6809d3-bfe1-42cb-ac29-245ec2907bfb.png)


# 02 Timetables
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

# 03 StaDa Station Daten
## Zusammenfassung
Übersicht über alle 5400 Stationen in Deutschland:
## Beispiel-Calls:
### Alle Bahnhöfe und Stationen:
`{
            "number": 1,
            "name": "Aachen Hbf",
            "mailingAddress": {
                "city": "Aachen",
                "zipcode": "52064",
                "street": "Bahnhofstr,  2a"
            },
            "category": 2,
            "priceCategory": 2,
            "hasParking": true,
            "hasBicycleParking": true,
            "hasLocalPublicTransport": true,
            "hasPublicFacilities": true,
            "hasLockerSystem": true,
            "hasTaxiRank": true,
            "hasTravelNecessities": true,
            "hasSteplessAccess": "yes",
            "hasMobilityService": "Ja, um Voranmeldung unter 030 65 21 28 88 (Ortstarif) wird gebeten",
            "hasWiFi": true,
            "hasTravelCenter": true,
            "hasRailwayMission": true,
            "hasDBLounge": false,
            "hasLostAndFound": true,
            "hasCarRental": false,
            "federalState": "Nordrhein-Westfalen",
            "regionalbereich": {
                "number": 4,
                "name": "RB West",
                "shortName": "RB West"
            },
            "aufgabentraeger": {
                "shortName": "NVR",
                "name": "Zweckverband Nahverkehr Rheinland GmbH"
            },
            "localServiceStaff": {
                "availability": {
                    "monday": {
                        "fromTime": "00:00",
                        "toTime": "24:00"
                    },
                    "tuesday": {
                        "fromTime": "00:00",
                        "toTime": "24:00"
                    },
                    "wednesday": {
                        "fromTime": "00:00",
                        "toTime": "24:00"
                    },
                    "thursday": {
                        "fromTime": "00:00",
                        "toTime": "24:00"
                    },
                    "friday": {
                        "fromTime": "00:00",
                        "toTime": "24:00"
                    },
                    "saturday": {
                        "fromTime": "00:00",
                        "toTime": "24:00"
                    },
                    "sunday": {
                        "fromTime": "00:00",
                        "toTime": "24:00"
                    },
                    "holiday": {
                        "fromTime": "00:00",
                        "toTime": "24:00"
                    }
                }
            },
            "timeTableOffice": {
                "email": "DBS.Fahrplan.NordrheinWestfalen@deutschebahn.com",
                "name": "Köln"
            },
            "szentrale": {
                "number": 15,
                "publicPhoneNumber": "0203/30171055",
                "name": "Duisburg Hbf"
            },
            "stationManagement": {
                "number": 45,
                "name": "Düsseldorf"
            },
            "evaNumbers": [
                {
                    "number": 8000001,
                    "geographicCoordinates": {
                        "type": "Point",
                        "coordinates": [
                            6.091499,
                            50.7678
                        ]
                    },
                    "isMain": true
                }
            ],
            "ril100Identifiers": [
                {
                    "rilIdentifier": "KA",
                    "isMain": true,
                    "hasSteamPermission": true,
                    "geographicCoordinates": {
                        "type": "Point",
                        "coordinates": [
                            6.091499,
                            50.7678
                        ]
                    }
                }
            ],
            "productLine": {
                "productLine": "Knotenbahnhof",
                "segment": "Großstadtknoten"
            }
        },`
https://api.deutschebahn.com/stada/v2/stations



# 04 Open Data ÖPNV
von Thorben
## Zusammenfassung
Eine API mit der alle relevanten Daten zum ÖPNV ermittelt werden können
https://www.opendata-oepnv.de/ht/de/api
[OpenData ÖPNV](https://www.opendata-oepnv.de/ht/de/organisation/delfi/startseite)
## Beispiel-Calls
### aktuelle Meldungen:
http://openservice-test.vrr.de/static03/XML_ADDINFO_REQUEST?outputFormat=XML&fitlerPublicationStatus=current
![image](https://user-images.githubusercontent.com/34376440/165907843-046394b6-15d8-408b-9c6e-c3b6d0fa302c.png)

### Daten zum Gelsenkirchener Hbf
https://openservice-test.vrr.de/static03/XML_DM_REQUEST?place_dm=Gelsenkirchen&placeState_dm=empty&type_dm=stop&name_dm=Hbf
![image](https://user-images.githubusercontent.com/34376440/165908989-15e1fac3-81d8-491e-ba50-9b56404622d2.png)

## Kategorien
Es lassen sich Infos zu folgenden Punkten ermitteln:
Datum & Uhrzeit, Haltepunkte, Linien, Stops, Routen, Pendlerfahrplan, Abfahrtsmonitor, Aushangfahrplan, aktuelle Meldungen

## Schwierigkeiten
Muss über bereitgestellten Test-Server ausgeführt werden
Lösung: Daten regelmäßig in DB schreiben und von dort abrufen

## Schnittstellen-Dokumentation
https://www.opendata-oepnv.de/fileadmin/Dokumentationen_etc/VRR/VRR_20181119_Dokumentation_XML_Schnittstelle_V1.3.pdf

# Anfrage DB API Marketplace

Sehr geehrtes DB API Marketplace-Team,

wir sind eine Studiengruppe der Wirtschaftsinformatik aus dem Münsterland und haben in dem laufenden Semester das Projekt bekommen mittels OpenData-Quellen ein Dashboard zu entwickeln. Die Projektarbeit erstreckt sich dabei auf das 4. Semester und eine Abgabe wird Anfang Juli fällig sein.

Unser Interesse ist dabei auf die OpenData-Webseite der Deutsche Bahn gefallen, da wir eine Auswertung der Deutschen Bahn sehr spannend finden und uns einige interessante Darstellungen erhoffen. Wir haben leider auch bemerkt, dass sich die Seite derzeit in einer Umstrukturierung befindet, aber der neue DB API Marketplace für das 2. Quartal 2022 angekündigt wurde.

Daher unsere Frage, ob Sie uns da einen genaueren Termin nennen oder wenn möglich bestenfalls sogar einen Zugang zur Verfügung stellen könnten?