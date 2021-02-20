# /api/registerUser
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


# /api/loginUser
Wenn der Hash ungültig ist, wird ein neuer generiert und zurück gegeben

Wenn NUR der hash angegeben wird, wird der User zurück gelifert, dem der Hash gehört.

Es müssen immer entweder der Hash oder ALLE ANDEREN Parameter angegeben werden
## POST
Params:
|Name|Type|Nullable|
|---|---|---|
|email|string|ja|
|passwort|string|ja|
|type|string|ja|
|hash|string|ja|

Rückgabe:
|Name|Type|
|---|---|
|username|string|
|verified|boolean|
|hash|string|
## Fehler
|Fehler|Beschreibung|
|---|---|
|Username or Password is invalid|User wurde nicht gefunden|
|Insuficient login Informaition|Es muss entweder der Hash oder ALLE ANDEREN Parameter angegeben werden|
***
# /api/changeUser
Ändert die angegebenen Informatoinen. Es wird nur das geändert, was auch angegeben wird
## POST
|Name|Type|Nullable|
|---|---|---|
|token|string|nein|
|username|string|ja|
|email|string|ja|
|firstName|string|ja|
|lastName|string|ja|
|oldPassword|string|ja|
|newPassword|string|ja|
***
# /api/getUser
Gibt die Userdaten zurück
## POST:
Params:
|Name|Type|Nullable|
|---|---|---|
|hash|string|nein|

Rückgabe:
|Name|Type|
|---|---|
|username|string|
|FirstName|string|
|LastName|string|
|email|string|
|verified|string|
***

# /api/checkLogin
## POST:
Params:
|Name|Type|Nullable|
|---|---|---|
|hash|string|nein|

Rückgabe:
|Name|Type|
|---|---|
|valid|boolean|
|verified|boolean|
***


# /api/sendMail
Falls der User die Mail noch einmal senden will
## POST
Params:
|Name|Type|Nullable|
|---|---|---|
|UserID|int|nein|
|hash|string|nein|
|email|string|nein|

|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|
|-1 not found|User wurde nicht gefunden|
|-1 Verification Code not found|Es wurde noch kein Verifikationscode erzeugt. Bitt an mich melden!|