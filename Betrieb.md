# /api/betrieb.json
## GET/POST:
* Firma //man muss die ID angeben
Addresse
* Ort
* PLZ
## Fehler:
* “-1 Firma“ //Firma existiert nicht

# /api/GetBetrieb.json
Liefert ALLE Standorte von einer bestimmten Firma
## POST
|Name|Type|Nullable|
|---|---|---|
|Firmenname|string|nein|
|UserID|int|nein|
|hash|string|nein|

|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|
|-1 Firma nicht gefunden||
|-1 zu viele Firmen gefunden||