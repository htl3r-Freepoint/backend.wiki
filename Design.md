# /api/GetDesign.json
## POST:
|Name|Type|Nullable|
|---|---|---|
|firmenname|string|nein|
|id|int|nein|
|hash|string|nein|
## Fehler:
|Fehler|Beschreibung|
|---|---|
|-1 Firma nicht gefunden||
|-1 zu viele Firmen gefunden||
|-1 invalid|hash ist nicht gültig|
# /api/SaveDesign.json
## POST:
Params:
|Name|Type|Nullable|Beispiel|
|---|---|---|---|
|name|string|ja|Name vom Design|
|datei|string|nein||
|firmanname|string|nein||
|typ|string|nein|Logo, Hintergrund, ...|
## Fehler:
|Fehler|
|---|
|-1 Firma nicht gefunden|
|-1 zu viele Firmen gefunden|
