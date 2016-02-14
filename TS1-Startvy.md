# TS:1 Startvy
## Testmiljör
* Webbläsare: Firefox 44.0

## Testfall:

### TF:1 Visa startvyn
Krav 1

Användningsfall: 1

Indata: Användaren försöker nå startvyn.

Utdata: Startvyn renderas ut.

* Steg 1: Användningsfall 1.
* Steg 2: En vy renderas ut för användaren bestående av en logotyp, en ruta med en fyr-sitsig soffa, en ruta med en fyra nallar, en startknapp samt en informations knapp.
* Steg 3: I den fyr-sitsiga soffan är de två sitsarna längst till vänster färgade.
* Steg 4: Bland nallarna är två av nallarna färgade i olika färger.

Efterkrav: Inga

### TF:2 Välja antal soffplatser
Krav 1

Användningsfall: 3

Indata: Användaren befinner sig på startvyn.

Utdata: En soffa innehållande 2-4 färglagda sitsar syns.

* Steg 1: Användningsfall 3.
* Steg 2: Soffkudden som blivit klickad/tryckt på färgläggs tillsammans med eventuella soffkuddar till vänster om den soffkudden
    * Steg 2.1: Om den markerade soffkudden redan är markerad så försvinner färgen från eventuella soffkuddar till höger om den soffkudden.
    * Steg 2.2: Om den markerade soffkudden är längst till vänster så färgläggs den och den närmaste högra soffkudden.

Efterkrav: Inga

### TF:3 Visa color picker
Krav 1

Användningsfall: 2

Indata: Användaren befinner sig på startvyn.

Utdata: Color picker rutan visas brevid björnen användaren klickat/tryckt på.

* Steg 1: Användningsfall 2.
* Steg 2: Användaren klickar/tryckar på en björn
* Steg 3: En ruta med färger visas brevid björnen

Efterkrav: Inga

### TF:4 Stäng color picker
Krav 1

Användningsfall: 2

Indata: Användaren befinner sig på startvyn och har precis tryckt på en björn för att få upp en color picker ruta.

Utdata: Color picker rutan försvinner.

* Steg 1: Användningsfall 2.
* Steg 2: Användaren trycker utanför color picker fönstret
* Steg 3: Color picker fönstret stängs ner

Efterkrav: Inga

### TF:5 Öppna informationsrutan
Krav 1

Indata: Användaren befinner sig på startvyn.

Utdata: En ruta med information visas.

* Steg 1: Användaren trycker på informations knappen
* Steg 2: En ruta visas med text som beskriver applikationen.

Efterkrav: Inga

### TF:6 Stäng informationsrutan
Krav 1

Indata: Användaren befinner sig på startvyn och tittar på informationen i informationsrutan.

Utdata: Informationsrutan försvinner.

* Steg 1: Användaren trycker utanför informationsrutan.
    * Steg 1.1: Användaren trycker istället på kryssen i informationsrutan.
* Steg 2: Informationsrutan försvinner.

Efterkrav: Inga
