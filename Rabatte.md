# /api/getRabatt
* POST:

|Name|Type|Nullable|
|---|---|---|
|hash|string|ja|
|firmenname|string|nein|

|Rückgabe|
|---|
|_companyName_|
|editRights|


# /api/saveRabatt
* POST:

|Name|Type|Nullable|
|---|---|---|
|hash|string|nein|
|firmanname|string|nein|
|price|float|ja|
|title|string|nein|
|text|string|ja|
|is_percent|boolean|nein|
|percentage|float|ja|
|value|int|nein|
|kategorie|string(mit ; getrennt)|ja|
|pos|string|nein|

|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|