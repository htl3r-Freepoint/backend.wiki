# /api/Userrabatte.json
## POST:
|Name|Typ|nullable|
|---|---|---|
|id|int|nein|
|UserID|int|nein|
|hash|string|nein|

|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|
-------------------------------------------

# /api/Userrabatte/use.json
## PUT:
* code
## Fehler:
* "-1 NotFound" //Rabatt wurde nicht gefunden
* "-1 tooMany" //wird ganz sicher nicht auftreten
* "-1 used" //Rabatt wurde schon einmal eingelöst