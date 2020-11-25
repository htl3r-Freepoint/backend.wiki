# /api/user.json
## GET/POST:
Params:
|Name|Type|Nullable|
|---|---|---|
|username|string|nein
|email|string|nein|
|vorname|string|ja|
|nachname|string|ja|
|passwort|string|nein|
|type|google|ja|
## Fehler:
|Fehler|Beschreibung|
|---|---|
|-1 Username|Username schon vorhanden|
|-1 Email|Email schon vorhanden|
|-1 Login not Accepted|Es MUSS entweder "google" oder null (für standart login) sein|