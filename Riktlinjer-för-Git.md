# Branches
## Nya features och brancher
När nya features ska läggas till görs en ny branch. Branchens namn ska vara kort, beskrivande, på engelska samt med inledande liten bokstav. När featuren är testad ska den mergas till `dev` och __absolut inte__ `master`. Därefter löses problem som eventuellt har uppstått i `dev`.

## Fortsätta implementera gamla features
Lämpligen uppdateras tidigare branch och arbetet fortsätts där.

## Buggar
När en bugg ska åtgärdas, som finns som en issue, skapas en ny branch som inleds med `issue#X`där `X` är numret på den issue som avses att åtgärdas.

## Refaktorering
Vid större refaktorering på __andras arbete__ rekommenderas att göra en ny branch.

## Master
Denna branch ska _alltid_ fungera. Uppdateras i slutet av varje iteration och alltid från grenen `dev`.

## Dev
Efter att en feature är implementerad mergas den branchen med `dev`. Därefter ska problem som kan ha uppstått åtgärdas i `dev`.

# Wiki
Wikin uppdateras efterhand och ska fungera som en renskriven spegling av det som skrivs i Google Drive. Detta då alla kan skriva samtidigt i Google Drive men inte i wikin. Däremot kommer det som står i wikin att följa med till kunden vid leverans och nästa team som eventuellt ska fortsätta med projektet har all dokumentation lättillgänglig.

## Undantag
Sidorna Roller, Riktlinjer för Git, samt Resurser behöver inte föregås av ett dokument i Google Drive.