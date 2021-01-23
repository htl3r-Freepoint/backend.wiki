# /api/SaveBetrieb.json
## GET/POST:
|Name|Type|Nullable|
|---|---|---|
|UserID|int|nein|
|hash|string|nein|
|firma|string|nein|
|addresse|string|nein|
|Ort|string|nein|
|PLZ|string|nein|
|laengengrad|string|ja|
|breitengrad|string|ja|
## Fehler:
|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|
|||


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