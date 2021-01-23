# /api/RegisterUser.json
## POST:
Params:
|Name|Type|Nullable|
|---|---|---|
|username|string|nein
|email|string|nein|
|vorname|string|ja|
|nachname|string|ja|
|passwort|string|nein|
|type|string|ja|

Rückgabe:
|Name|Type|
|---|---|
|email|string|
|username|string|
|verified|boolean|
|id|int|
|hash|string|
## Fehler:
|Fehler|Beschreibung|
|---|---|
|-1 Username|Username schon vorhanden|
|-1 Email|Email schon vorhanden|
|-1 Login not Accepted|Es MUSS entweder "google" oder null (für standart login) sein|

***


# /api/loginUser.json
Wenn der Hash ungültig ist, wird ein neuer generiert und zurück gegeben
## POST
Params:
|Name|Type|Nullable|
|---|---|---|
|email|string|nein|
|passwort|string|nein|
|type|string|ja|

Rückgabe:
|Name|Type|
|---|---|
|email|string|
|username|string|
|verified|boolean|
|id|int|
|hash|string|
## Fehler
|Fehler|Beschreibung|
|---|---|
|-1 Too Many|Es wurden zu viele User gefunden(SEHR unwarscheinlich)|
|-1 Not found|User wurde nicht gefunden|
***

# /api/sendMail.json
## POST
Params:
|Name|Type|Nullable|
|---|---|---|
|UserID|int|nein|
|email|string|nein|