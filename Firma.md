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

***

# /api/updateCompany
## POST:
|Name|Type|Required|
|---|---|---|
|token|string|yes|
|companyName|string|yes|
|logo|string(datei)|no|
|email|string|no|
|conversionRate|float|no|