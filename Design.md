# /api/GetDesign.json
## POST:
|Name|Type|Nullable|
|---|---|---|
|firmenname|string|nein|
## Fehler:
|Fehler|
|---|
|-1 Firma nicht gefunden|
|-1 zu viele Firmen gefunden|
# /api/SaveDesign.json
## POST:
Params:
|Name|Type|Nullable|Beispiel|
|---|---|---|---|
|name|string|ja||
|datei|string|nein||
|firmanname|string|nein||
|typ|string|nein|Logo, Hintergrund, ...|
## Fehler:
|Fehler|
|---|
|-1 Firma nicht gefunden|
|-1 zu viele Firmen gefunden|
