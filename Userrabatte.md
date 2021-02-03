# /api/getUserrabatte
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

# /api/useUserrabatte
## POST:
|Name|Type|Nullable|Beschreibung|
|---|---|---|---|
|hash|string|nein||
|code|string|nein|Gutscheincode|

***

# /api/addUserrabatte
Diese Schnittstelle kann man aufrufen, wenn ein User einen neuen Rabatt gekauft hat. Es werden dann automatisch die Punkte abgezogen.

Zurück gegeben wird der neue Rabatt Code
## POST:
|Name|Type|Nullable|
|---|---|---|
|hash|string|nein|
|firmenName|string|nein|
|rabattID|int|nein