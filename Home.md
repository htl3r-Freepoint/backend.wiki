# /api/firma.json
## GET/POST:
* owner
* Name
* kontakt
* XEuro
* datei
* domain
## Fehler:
* “-1 Firmenname“ //Firmenname existiert schon
* “-1 Domain“ //Domain existiert schon
* “-1 Missing“ //Eine oder mehrere Sachen wurden nicht ausgefüllt
# /api/punkte.json
GET
# /api/{id}/rabatt.json //{id} = Firma ID; Wenn {id} < 0 --> Dann gibt es alle Rabatte aus
GET

# /api/betrieb.json
## GET/POST:
* Firma //man muss die ID angeben
Addresse
* Ort
* PLZ
## Fehler:
* “-1 Firma“ //Firma existiert nicht

# /api/user.json
## GET/POST:
* username
* email
* vorname
* nachname
* passwort
* type //entweder null oder "google"
## Fehler:
* “-1 Username“ //Username schon vorhanden
* “-1 Email” //Email schon vorhanden
* "-1 Login not Accepted" // Es MUSS entweder "google" oder null (für standart login) sein

# /api/{id}/Userrabatte.json //{id} --> Rabatt Code; Wenn < 0 --> liefert alle zurück
GET

# /api/Add_QrCode_API.json
## POST:
* Code
* UserId
## Fehler:
* “-1 vorhanden” //QR-Code gibt es schon
* “-1 Kassa” //Die Kasse vom Betrieb gibt es nicht

# /api/Userrabatte/use.json
## PUT:
* code
## Fehler:
* "-1 NotFound" //Rabatt wurde nicht gefunden
* "-1 tooMany" //wird ganz sicher nicht auftreten
* "-1 used" //Rabatt wurde schon einmal eingelöst