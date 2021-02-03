# /api/registerCompany
## POST:
Eine neue Firma Registrieren:
|Name|Type|Required|
|---|---|---|
|Name|sting|yes|
|conversionRate|int|no|
|email|string|yes|
|logo|date(string)|no|
|hash|string|yes|
## Fehler:
|Fehler|Beschreibung|
|---|---|
|-1 Firmenname|Firmenname existiert schon|
|-1 Domain|Domain existiert schon|
|-1 Missing|Eine oder mehrere Sachen wurden nicht ausgefüllt|
|-1 invalid|Hash ist nicht gültig|

***
# /api/getCompany
Wenn kein Company Name angegeben wird, werde alle Firmen vom User zurück gegeben
## POST:
|Name|Type|Required|
|---|---|---|
|hash|string|yes|
|companyName|string|no|

Rückgabe:
|Name|
|---|
|owner|
|companyName|
|contactMail|
|conversionRate|
|logo|
|domain|