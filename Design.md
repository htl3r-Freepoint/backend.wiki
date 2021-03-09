# /api/getDesign
## POST:
|Name|Type|Nullable|
|---|---|---|
|firmenname|string|nein|
|id|int|nein|
|hash|string|nein|

# /api/saveDesign
## POST:
Params:
|Name|Type|Nullable|Beispiel|
|---|---|---|---|
|name|string|ja|Name vom Design|
|datei|string|ja||
|firmanname|string|nein||
|typ|string|nein|Logo, TextColor, BannerColor, BackgroundColor, PrimaryColor, ...|
|farbcode|string|ja|#0xFFFFFF|
|hash|string|nein||