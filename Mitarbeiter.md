# /api/addMitarbeiter
## Post:
|Name|Type|Nullable|
|---|---|---|
|hash|string|nein|
|firmenname|string|nein|
|email|string|nein|
|rechte|int|ja|

***

# /api/removeMitarbeiter
## Post:
|Name|Type|Nullable|
|---|---|---|
|hash|string|nein|
|firmenname|string|nein|
|email|string|nein|

***

# /api/editMitarbeiter
## Post:
|Name|Type|Nullable|
|---|---|---|
|hash|string|nein|
|firmenname|string|nein|
|email|string|nein|
|rechte|int|nein|

***

Rechte: 
* 0: Kunde
* 1: Angestellte
* 2: Verwalter
* 3: Owner