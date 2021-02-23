# /api/getStatistik
Gibt die Statistik vom allen Geschäften (vom User, dem der Hash gehört) zurück
## POST
|Name|Type|Nullable|
|---|---|---|
|token|string|nein|

Rückgabe:
|Name|Type|
|---|---|
|app starts|int|
|coupons bought|int|
|used coupons|int|
|qr-codes scanned|int|