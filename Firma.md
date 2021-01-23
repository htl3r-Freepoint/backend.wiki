# /api/firma.json
## POST:
Eine neue Firma Registrieren:
|Name|Type|Nullable|
|---|---|---|
|owner|string|nein|
|Name|sting|nein|
|kontakt|string|nein|
|XEuro|int|nein|
|datei|string|nein|
|domain|string|nein|
|UserID|int|nein|
|hash|string|nein|
## Fehler:
|Fehler|Beschreibung|
|---|---|
|-1 Firmenname|Firmenname existiert schon|
|-1 Domain|Domain existiert schon|
|-1 Missing|Eine oder mehrere Sachen wurden nicht ausgefüllt|
|-1 invalid|Hash ist nicht gültig|