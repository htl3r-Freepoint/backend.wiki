# /api/GetRabatt.json
* POST:

|Name|Type|Nullable|
|---|---|---|
|UserID|int|nein|
|hash|string|nein|
|FirmaID|int|ja|

|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|

# /api/SaveRabatt.json
* POST:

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