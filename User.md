# /api/user.json
## GET/POST:
Params:
|Name|Type|
|---|---|
|username|string|
* email
* vorname //sollte null sein
* nachname //sollte null sein
* passwort 
* type //entweder null oder "google"
## Fehler:
* “-1 Username“ //Username schon vorhanden
* “-1 Email” //Email schon vorhanden
* "-1 Login not Accepted" // Es MUSS entweder "google" oder null (für standart login) sein
