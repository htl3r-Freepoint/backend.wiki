# /api/GetUserrabatte.json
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

# /api/UseUserrabatte.json
## PUT:
Frag mich nicht, warum ich PUT gewählt habe XD
|Name|Type|Nullable|Beschreibung|
|---|---|---|---|
|UserID|int|nein||
|hash|string|nein||
|code|string|nein|Gutscheincode|
## Fehler:
|Fehler|Beschreibung|
|---|---|
|-1 invalid|Hash ist nicht gültig|
|-1 NotFound|Rabatt wurde nicht gefunden|
|-1 tooMany|wird ganz sicher nicht auftreten|
|-1 used|Rabatt wurde schon einmal eingelöst|