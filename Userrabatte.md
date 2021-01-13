# /api/Userrabatte.json
## POST:
|Name|Typ|nullable|
|---|---|---|
|id|int|nein|

-------------------------------------------

# /api/Userrabatte/use.json
## PUT:
* code
## Fehler:
* "-1 NotFound" //Rabatt wurde nicht gefunden
* "-1 tooMany" //wird ganz sicher nicht auftreten
* "-1 used" //Rabatt wurde schon einmal eingelöst