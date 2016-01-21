# Github

## Branches
### Nya features och brancher
När nya features ska läggas till görs en ny branch. Branchens namn ska vara kort, beskrivande, på engelska samt med inledande liten bokstav. När featuren är testad ska den mergas till `dev` och __absolut inte__ `master`. Därefter löses problem som eventuellt har uppstått i `dev`.

### Fortsätta implementera gamla features
Lämpligen uppdateras tidigare branch och arbetet fortsätts där.

### Buggar
När en bugg ska åtgärdas, som finns som en issue, skapas en ny branch som inleds med `issue#X`där `X` är numret på den issue som avses att åtgärdas.

### Refaktorering
Vid större refaktorering på __andras arbete__ rekommenderas att göra en ny branch.

### Master
Denna branch ska _alltid_ fungera. Uppdateras i slutet av varje iteration och alltid från grenen `dev`.

### Dev
Efter att en feature är implementerad mergas den branchen med `dev`. Därefter ska problem som kan ha uppstått åtgärdas i `dev`.

## Wiki
Wikin uppdateras efterhand och ska fungera som en renskriven spegling av det som skrivs i Google Drive. Detta då alla kan skriva samtidigt i Google Drive men inte i wikin. Däremot kommer det som står i wikin att följa med till kunden vid leverans och nästa team som eventuellt ska fortsätta med projektet har all dokumentation lättillgänglig.

### Undantag
Sidorna Roller, Riktlinjer för Git, samt Resurser behöver inte föregås av ett dokument i Google Drive.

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
