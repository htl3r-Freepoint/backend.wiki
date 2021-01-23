# /api/AddQrCode.json
## POST:
|Name|Type|Nullable|
|---|---|---|
|UserID|int|nein|
|hash|string|nein|
|Code|sting|nein|
## Rückgabe:
Anzahl an Punkte von User XXX Bei Geschäft XXX
## Fehler:
|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|
|-1 vorhanden|QR-Code gibt es schon|
|-1 Kassa|Die Kasse vom Betrieb gibt es nicht|