# TS:1 Startvy
## Testmiljör
* Webbläsare: Firefox 44.0

## Testfall:

### TF:1 Visa startvyn
Krav 1

Användsningsfall: 1

Indata: Användaren försöker nå startvyn.

Utdata: Startvyn renderas ut.

* Steg 1: Användningsfall 1.
* Steg 2: En vy renderas ut för användaren bestående av en logotyp, en ruta med en fyr-sitsig soffa, en ruta med en fyra nallar, en startknapp samt en informations knapp.
* Steg 3: I den fyr-sitsiga soffan är de två sitsarna längst till vänster färgade.
    * Steg 3.1: Om användaren kommer från ett redan startat spel, så är antalet färgade sitsar från vänster samma som det i användarens senaste spel.
* Steg 4: Bland nallarna är två av nallarna färgade i olika färger.
    * Steg 4.1: Om användaren kommer från ett redan startat spel, så är antalet färgade björnar samma som det i användarens senaste spel. Björnarna är färgade i samma färger som björnarna i användarens senaste spel.

Efterkrav: Inga

### TF:2 Välja antal soffplatser
Krav 1

Användsningsfall: 3

Indata: Användaren befinner sig på startvyn.

Utdata: En soffa innehållande 2-4 färglagda sitsar syns.

* Steg 1: Användningsfall 3.
* Steg 2: Soffkudden som blivit klickad/tryckt på färgläggs tillsammans med eventuella soffkuddar till vänster om den soffkudden
    * Steg 2.1: Om den markerade soffkudden redan är markerad så försvinner färgen från eventuella soffkuddar till höger om den soffkudden
    * Steg 2.2: Om den markerade soffkudden är längst till vänster så färgläggs den och den närmaste högra soffkudden upp.

Efterkrav: Inga

### TF:3 Välj björn
Krav 1

Användsningsfall: 2

Indata: Användaren befinner sig på startvyn.

Utdata: En vald björn är färglagd.

* Steg 1: Användningsfall 2.
* Steg 2: Brevid björnen som blivit klickad/tryckt körs TF:4.
    * Steg 2.1: Om björnen var färglagd, så försvinner färgen från björnen. Hoppa över steg 3.
        * Steg 2.1.1: Om björnen var en av två färgade björnar (eller färre), så försvinner inte färgen från björnen. Fortsätt till steg 3.
* Steg 3: Björnen färgas enligt TF:4.
    * Steg 3.1: Om björnen var färglagd redan innan färgas inte björnen.

Efterkrav: Inga

### TF:4 Färglägga björn
Krav 1

Användsningsfall: 2

Indata: Användaren befinner sig på startvyn och har precis tryckt på en björn.

Utdata: Björnen färgläggs.

* Steg 1: Användningsfall 2.
* Steg 2: En ruta visas med 8st fördefinerade färger. Om det redan finns färglagda björnar så är deras färger överstrukna och kan inte väljas.
* Steg 3: När användaren klickar/trycker på en färg så försvinner rutan.
    * Steg 3.1: Om användaren klickade/tryckte på en överstruken färg försvinner inte rutan, börja om vid steg 2.
    * Steg 3.2: Om användaren istället klickade/tryckte utanför rutan försvinner rutan.
* Steg 4: Björnen färgas i den valda färgen.
    * Steg 4.1: Om ingen färg valdes så förblir björnen i det tillstånd den var innan.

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
* Steg 2: Informationsrutan försvinner.

Efterkrav: Inga
