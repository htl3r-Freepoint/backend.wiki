# /api/getRabatt
* POST:

|Name|Type|Nullable|
|---|---|---|
|UserID|int|nein|
|hash|string|nein|
|FirmaID|int|ja|

|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|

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

|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|