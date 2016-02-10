# Github

## Branches
### Nya features och brancher
När nya features ska läggas till görs en ny branch. Branchens namn ska vara kort, beskrivande, på engelska samt med inledande liten bokstav. När featuren är testad ska den mergas till `development` och __absolut inte__ `master`. Därefter löses problem som eventuellt har uppstått i `development`. Sista ska branchen som nu blivit inaktuell tas bort.

### Buggar
När en bugg ska åtgärdas, som finns som en issue, skapas en ny branch som inleds med `issue#X`där `X` är numret på den issue som avses att åtgärdas.

### Refaktorering
Vid större refaktorering på __andras arbete__ rekommenderas att göra en ny branch.

### Master
Denna branch ska _alltid_ fungera. Uppdateras i slutet av varje iteration och alltid från grenen `development`.

### Development
Efter att en feature är implementerad mergas den branchen med `development`. Därefter ska problem som kan ha uppstått åtgärdas i `development`.

## Wiki
Wikin uppdateras efterhand och ska fungera som en renskriven spegling av det som skrivs i Google Drive. Detta då alla kan skriva samtidigt i Google Drive men inte i wikin. Däremot kommer det som står i wikin att följa med till kunden vid leverans och nästa team som eventuellt ska fortsätta med projektet har all dokumentation lättillgänglig.

### Undantag
Sidorna Roller, Riktlinjer för Git, samt Resurser behöver inte föregås av ett dokument i Google Drive.

# Kodstandard

All kod ska följa de reglerna som finns i `.eslintrc` i repositoriet.

# Trello

## Användningsområde

Trello används i projektet som kanbantavla där alla projektets uppgifter dokumenteras. Detta för att få en översikt över vad som är gjort, vem som jobbar på vad och hur mycket som är kvar.

För mer information om hur själva applikationen fungerar se Trellos egna guider här: https://trello.com/guide

## Listor
På brädan finns det fyra olika listor:

#### Backlog
Här läggs alla kort med uppgifter som skall göras.
#### In progress
Här läggs alla kort som någon jobbar på. Personen som jobbar med kortet ska även lägga till sig som member på kortet.

Om du vet med dig att du inte kommer jobba mer med ett kort på ett tag så lägg tillbaka det i backloggen och skriv en kommentar med nuvarande status på kortet.
#### Blocked
Här läggs kort som av någon anledning fastnat. T.ex. väntar på svar från kunden, om man kört fast kodmässigt och behöver hjälp eller om det finns andra kort som måste bli klar först.

#### Done
Här läggs kort som är testade och klara.

## Namnstandard för kort

[Kravnummer] Kort beskrivning av uppgiften

_Exempel: [2.1] Skapa grafik för nallebjörn_

Finns inget kravnummer kan [övr] användas.

#### Labels
Det finns fyra olika labels för kort

###### Feature - Grön
En ny feature som ska implementeras
###### Priority - Gul
Brådskande uppgifter
###### Issue - Röd
Kort som är kopplade till en issue på Github (Länka till issuen i kortet).
###### Documentation - Lila
Uppgifter som har med projektet att göra men inte är kod t.ex. kundkontakt, rapporter, dokumentation m.m.

Om kortet inte har en label så räknas det som koduppgifter t.ex. buggfixar, refaktorisering m.m.

# Planering

## SCRUM och UP

Varje vecka planeras konkreta tasks för 15 timmar / person. Detta för att göra det möjligt att alla ansvariga, vilket är alla i teamet, ska kunna lägga 5 timmar / person på att sköta sina ansvarsområden. Varje task anges i hela timmar.

### Trello

Vår backlog finns på Trello.

### Slack

Vår officiella diskussionskanal.

### Skype

Används enbart vid telefonmöten. Google Hangouts används som backup.

### Möten

Respektera mötestider. Undvik att tala i mun, vi är många i gruppen så vi får gemensamt se till att alla kan komma till tals. Försök hålla mötena korta och effektiva, var väl förberedd inför mötena och läs igenom agendan i förväg. Sådant som inte behöver tas i helgrupp behöver inte diskuteras när vi är alla samlade i ett möte.

### Iterationsplanering

Varje måndag morgon utförs iterationsplaneringen enligt följande agenda. Till mötet ska projektansvariga ta med en backlog med tasks som har högst prio just nu. Tillsammans ska tiden uppskattas för varje task och varje task ska få en ägare. Mötet är varje måndag 09:30-11:00.

### Daily Scrum

Varje morgon inleds med ett daily scrum möte där läget kollas av och alla uppdaterar varandra. Mötet 08:15-08:30 tisdag till fredag. Mötet är frivilligt men det är önskvärt att daliy scrum på Drive uppdateras.

### Handledarmöte

Handledarmöte är på måndagar 09:00-09:30.

### Tidsplanering

#### Status

 - In progress
 - Blocked
 - Done

#### Skattad tid

Avrundas till närmsta heltimme.

#### Verklig tid

Avrundas till närmsta kvart.

#### Iteration

En iteration är måndag till fredag. Iterationsplaneringen görs på måndag morgon och analyser, tidsrapportering och så vidare ska vara inne senast måndag 08:00 så att projektansvariga kan sammanställa veckan måndag morgon innan iterationsplaneringen.
