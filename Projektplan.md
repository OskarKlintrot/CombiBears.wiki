# Projektplan - Matematikdidaktik

## Projektnamn
Teddysofa

## Kund med kontaktuppgift
Namn: Jorryt van Bommel    
E-post: jorryt.vanbommel@kau.se    
Tel: 054-700 23 15    

Backup-kontakt:  Hanna.palmer@lnu.se

## Uppdragstagare med kontaktuppgifter
Ingela Bladh, ib222dp, ib222dp@student.lnu.se    
Oskar Klintrot, oklib08, oklib08@student.lnu.se    
Micael Persson, mp222si, mp222si@student.lnu.se    
Johnny Pesola, jp222px, johnny@pesola.eu    
Carolina Skov Pedersen, cs222wa, cs222wa@student.lnu.se    
Daniel Vedin, dv222bk, dv22bk@student.lnu.se    
Marco Villegas Tello, mv222fp, mv222fp@student.lnu.se    
Lisa Westlund, lw222gu, lw222gu@student.lnu.se    

## Bakgrund
Kunden är professor i matematikdidaktik och vill ha en applikation som hjälper barn i åldrarna 6-9 år att träna och utforska det matematiska området kombinatorik och då specifikt permutationer med n = 2/3/4. Kunden har inte hittat någon applikation för yngre barn som adresserar detta område, därav anledningen till att de anmälde sin idé till den här kursen.

## Syfte
Att ta fram en applikation som hjälper elever i ovanstående åldersgrupp att lära sig kombinatorik på ett pedagogiskt och barnvänligt sätt, utan att förlita sig på skriftliga instruktioner. Applikationen ska användas i skolundervisningen.

### Frågeställningar
 - Går det att göra en applikation som fungerar för iPad och som går att läggas upp på Apple App Store?
 - Går det att göra applikationen offline-first?
 - Är det möjligt att göra applikationen obereonde av att användaren är läskunnig?
 - Går det att skriva koden och dokumentationen så att andra utvecklare kan fortsätta utveckla applikationen efter att vi har levererat den till kunden?

### Avgränsningar
 - Applikationen ska inte använda några instruktioner via ljud
 - Kunden själv ansvarar för att applikationen publiceras på App Store, inte vi i projektgruppen
 - Ingen data ska lagras persistent
 - Ingen highscore eller liknande kommer finnas

## Resurser

### Kompetenser

#### Ingela Bladh

Javascript, CSS, HTML

#### Oskar Klintrot

Javascript, CSS, HTML, React, Redux, Webpack

#### Micael Persson

Javascript, CSS, HTML

#### Johnny Pesola

Javascript, CSS, HTML, Cordova, Adobe CC Suite

#### Carolina Skov Pedersen

Javascript, CSS, HTML, Adobe CC Suite

#### Daniel Vedin

Javascript, CSS, HTML, Adobe CC Suite

#### Marco Villegas Tello

Javascript, CSS, HTML

#### Lisa Westlund

Javascript, CSS, HTML, Adobe CC Suite

### System
 - Slack
 - Trello
 - Google Drive
 - Skype
 - GitHub
 - Personlig IDE eller Text Editor
 - Visual Studio för att rita arkitektur

### Budget
0:-

## Tidplan för projektet

### Milstolpar per iteration

#### Iteration 2 - 2016-02-07
 - Vision signerad av kund och alla projektintressenter är överens
 - Stora tekniska risker undanröjda
 - Projektet verkar i storlek/tid uppskattas att vara genomförbart med tillgängliga resurser
 - Skickat material till referentgrupp för Inception

#### Iteration 4 - 2016-02-21
 - Mjukvaruarkitektur fastställd och levererad, alla projektdeltagare är medvetna och förstår arkitekturen.
 - Alla tekniska risker undanröjda
 - Rutiner för testning fastställda
 - Projektet uppskattas att vara genomförbart med bakgrund av den fastställda mjukvaruarkitekturen.
 - Skicka material till referentgrupp för Elaboration

#### Iteration 7 - 2016-03-13
 - Mjukvaran utvecklad och färdig för slutleverans.
 - Tillvägagångssätt för slutleverans överenskommen med kund.
 - Mailat referentgrupp material för Construction

#### Iteration 8 - 2016-03-20
 - Slutligt acceptanstest genomfört och godkänt av kund.

#### Avslut - 2016-03-31
 - All dokumentation färdig
 - Slutleverans
 - Examination

## Storleksuppskattningar av systemet

### Antal användarfall
10-15.

### Antal sidor
Applikationen består av fyra stycken grundvyer, som sedan förändras utifrån användarens val.

## Kommunikationsplan

### Intern kommunikation
I början av varje iteration hålls ett möte över Skype för att planera kommande iteration. Varje morgon hålls Daily Scrum-möten där projektets status stäms av och eventuella frågetecken reds ut. Övriga diskussioner sker via gruppens kanal på Slack.

### Extern kommunikation med kunden

* Leverans och uppdateringsmöten varje måndag eftermiddag kl. 15.15.  
   * Kommunikationssätt: Skypesamtal.
* Eventuella extramöten på torsdagseftermiddagar (när som helst).  
   * Kommunikationssätt: Chatt eller E-post, Skypesamtal vid behov.

Kunden är inte tillgänglig under v.4 (ons-fre) samt sportlovsveckan, v.9. Backup-kontakt är Hanna Palmer, Hanna.palmer@lnu.se.

## Projektorganisation

![Projektorganisationen](pics/Projektplan.png)

### Ansvarsfördelning

#### Ansvar som är lika för alla roller
Alla ansvariga skriver en kort analys av föregående iteration inom sitt ansvarsområde. Analysen ska vara inne vid iterationens slut. Alla ansvarar för att fylla i projektens dokument, till exempel projektplanen och risklistan.

#### Projektledare, Lisa Westlund och Oskar Klintrot
Ansvarar för iterationsplanering. Ansvarar för sammanställning av tidsplaner. Övergripande ansvarar för gemensamma dokument som hanterar projektstyrning. Ansvarar för wikin. Ansvarar för dokumentstrukturen. Ansvarar för konflikthantering och andra mjuka frågor. Ansvarar för att boka möten.

#### Testansvarig, Daniel Vedin och Marco Villegas Tello
Ansvarar för gemensamma dokument kring testning. Ansvarar för testprotokoll. Ansvarar för att test cases skrivs ner. Ansvarar inte för enhetstestning. Ansvarar inte för koden utan för att testning genomförs.

#### Tekniskt ansvarig, Micael Persson och Johnny Pesola
Ansvarar för publiceringen av applikationen. Ansvarar för applikationens arkitektur. Ansvarar för riktlinjer för versionshantering. Ansvarar för riktlinjer kring kodstandard. Ansvarar för riktlinjer kring issues. Ansvarar för ägare till issues. Ansvarar för val av tekniska lösningar. Ansvarar inte för andras buggar eller undermålig kod.

#### Kund/Krav-ansvarig, Ingela Bladh och Carolina Skov Pedersen
Ansvarar för kundkontakt. Ansvarar för leverans till kund vid varje iteration. Ansvarar för att uppdatera resten av gruppen efter kundmöten. Ansvarar för kravspecifikationen.
