# Användartestriktlinjer
## Introduktion
Detta dokument beskriver riktlinjer för hantering och genomförande av användartester. Syftet med dokumentet är att ge en översikt över hur användartester är avsedda att användas, samt saker man bör tänka på när man genomför testerna.
## Syfte
Syftet med användartester i vårt projekt är att få en känsla av vad användare tycker om applikationen, hur dom använder applikationen, samt identifiera förbättrningspunkter i applikationen. Vårt projekt använder användartester i slutskedet av projeketet. Anledningarna till detta är många, men den dominerande anledningen är att hela applikationen ses som en helhet som måste vara i ett fungerande tillstånd innan utomstående kan testa.

Syftet med användartester är inte att hitta buggar, men om sådana hittas under testningen så är det så klart en positivt sidoeffekt.
## Målgrupp
Den primära målgruppen består av barn mellan 6-9 år. Inga andra förutsättningar finns. Den primära målgruppens mål är att spela spelet.
### Sekundär målgrupp
Den sekundära målgruppen är vuxna i den primära målgruppens närhet. Detta kan vara lärare, släktingar eller liknande. Den sekundära målgruppens mål är att hjälpa och stötta den primära målgruppen att spela spelet. Den sekundära målgruppen vill även ha information angående applikationen på ett snabbt och behändigt sätt.
## Aktörer
I användartestningen så finns det två primära aktörer; Dessa är 'Användaren' och 'Testövervakaren'. Användaren är den person som genomför användartestningen och testövervakaren är den som mäter och dokumenterar testresultatet. Användaren måste komma från målgruppen medan testövervakaren kan vara vilken person som helst.

Det finns även en sekundär aktör: 'Publik'. Denna aktör har egentligen ingenting med testet att göra, men kan likväl ändra resultatet av användartestet genom att agera tillsammans med användaren. Det är att rekommendera att publiken inte interagerar med användaren under testet. Om en interaktion inträffar måste testövervakaren dokumentera detta.
## Plattform
Applikationen är utvecklad med avseende på iPads men för användartestningens skull så behövs ingen iPad. Syftet med användartestningen är inte att se att applikationen fungerar på iPad utan vad användaren tycker om den. Det går därför bra att användaren testar applikationen på en annan plattform. Testövervakaren bör dock kolla på förhand att applikationen fungerar dugligt på den valda plattformen.
## Testprocessen
Testprocessen börjar egentligen från den stund användaren får reda på att han eller hon ska testa applikationen. Allting som testövervakaren säger och gör innan, under och efter testning kan ändra användarens uppfattning om applikationen. Det är därför mycket viktigt att testövervakaren följer anvisningarna nedan noggrant!
### Innan testet börjar
När användaren introduceras till möjligheten att vara testsubjekt för användartestning så är det viktigt att allting hålls så diffust som möjligt.

**Dålig Introduktion**
> Vill du testa en applikation som går ut på att placera nallar på en soffa i olika kombinationer, för att hitta så många kombinationer som möjligt?

**Bra introduktion**
> Vill du testa en applikation som går ut på att träna kombinatorik?

**Ännu bättre introduktion**
> Vill du testa en applikatione?

Introduktionen måste så klart anpassas till målgrupp men viktigt är att inte avslöja detaljer i applikationen.
### Under testning
Börja testningen med att öppna applikationen och ge över kontrollen till användaren. Berätta för användaren att du inte svara på dennes frågor om han eller hon inte sitter helt fast och inte kan komma vidare. Användaren ska använda applikationen så självständigt som möjligt. Om användaren vill, så får användaren gärna högt berätta varje steg som denne genomför i applikationen, det blir då enklare för testövervakaren.

Be användaren att genomföra sin primära uppgift, men håll det så diffust som möjligt.

**Dålig uppgift**
> Starta spelet genom att klicka på knappen där, efter att du valt soffa och nallar. Sedan placerar du nallar i soffan och sparar kombinationer tills du har hittat alla.

**Bra uppgift**
> Spela en omgång

Medan användaren testar, notera hur användaren använder applikationen. Man kan använda punktlistan nedan som hjälp:
* Fastnar användaren någonstans?
* Tycker användaren att någonting är förvirrande?
* Verkar användaren tycka att applikationen är intressant?
* I vilken ordning använder användaren applikationens funktioner?
* Missade användaren någon funktion?
* Vilka reaktioner har användaren när denne använder applikationen? (glad, ledsen, irriterad och etc)

Tänk på att inte kommentera användarens användning högt.

Om användaren har missat att använda funktioner i applikationen efter att användaren har kört igenom sin primära uppgift, be användaren göra sin primära uppgift igen, notera skillnader i användandet. Om användaren missar funktionerna igen, be användaren testa dessa specifikt.
### Efter testning
Gör en kort intervju med användaren. Frågor som är relevanta här är bland annat:
* Vad tycker du om applikationen?
* Vad det någonting som kändes konstigt?
* Hur enkel var applikationen att använda?
* Vad gillade du mest med applikationen?
* Vad gillade du minst med applikationen?
* Kan någonting förbättras?
* Tyckte du att någonting saknades i applikationen?

Även frågor specifika för en speciell målgrupp kan ställas så som 'Var det enkelt att hitta information om applikationen? (sekundära målgruppen)'.
### Dokumentation
Dokumentationen av användartestet sker i friform utan mall. Ta här upp allt som har med det specifika användatestet att göra.
## Sammanställning
Efter att alla användarfall har genomförts sammanställs deras dokumentation. Här identifieras alla problem som uppstått för användarna i testerna med förslag om hur dessa problem kan åtgärdas. Här listas även, om sådana gavs, alla förslag som användare gett.
