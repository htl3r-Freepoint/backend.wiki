# /api/registerCompany
## POST:
Eine neue Firma Registrieren:
|Name|Type|Nullable|
|---|---|---|
|Name|sting|nein|
|conversionRate|int|ja|
|email|string|nein|
|logo|date(string)|ja|
|hash|string|nein|
## Fehler:
|Fehler|Beschreibung|
|---|---|
|-1 Firmenname|Firmenname existiert schon|
|-1 Domain|Domain existiert schon|
|-1 Missing|Eine oder mehrere Sachen wurden nicht ausgefüllt|
|-1 invalid|Hash ist nicht gültig|