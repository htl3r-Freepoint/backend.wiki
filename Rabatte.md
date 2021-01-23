# /api/{id}/rabatt.json
//{id} = Firma ID; Wenn {id} < 0 --> Dann gibt es alle Rabatte aus
* GET
* POST

|Name|Type|Nullable|
|---|---|---|
|UserID|int|nein|
|hash|string|nein|
|fk_firma_id|int|nein|
|beschreibung|string|nein|
|rabattBeschreibung|string|nein|
|datei|string|noch nicht|
|XEuro|int|nein|

|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|