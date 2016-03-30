
# Kravspecifikation

För komplett kravspecifikation i tabellform: [Kravspecifikation](Krav.pdf)

## Baskrav
1. I applikationen ska man kunna placera ut olikfärgade björnar i en soffa och när man slutat spela få reda på om man hittat alla olika sätt björnarna kan placeras i soffan på
2. Applikationen ska fungera på en iPad (och helst kunna laddas ner från App Store)
3. Applikationen ska fungera i offline-läge
4. Layouten ska vara barnvänlig (inga skriftliga instruktioner)


# Krav

## Krav U1 - Starta en spelomgång
###Beskrivning 
På startsidan ska man kunna välja antal björnar och en soffa (U2, U3). När man har valt antal björnar och en soffa klickar användaren på en startknapp. Då ska applikationen räkna ut alla möjliga permutationer och visa spelplanen; en soffa i mitten och de björnar man valt att spela med i nedre vänstra kanten. En spalt, där sparade permutationer kommer att visas, ska synas i högerkanten.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1|Functional|[U2](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u2---v%C3%A4lja-antal-bj%C3%B6rnar-att-spela-med-2-4-st), [U3](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u3---v%C3%A4lja-en-soffa-att-spela-med-2-3-eller-4-platser), [U12](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u12---f%C3%B6rst%C3%A5-vad-meny-knappar-betyder)|[TS:3 TF:1](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy), [TS:4 TF:1](https://github.com/OskarKlintrot/1dv411-project/wiki/TS4-Sparade-permutationer-i-spelvyn)|Implementerat|

## Krav U2 - Välja antal björnar att spela med (2-4 st)
###Beskrivning 
Det ska finnas en cirkel med två björnar i och två pilar. Användaren ska kunna bläddra mellan två, tre och fyra björnar genom att använda pilarna. När man klickar på en björn ska en pratbubbla med björnarnas accessoarer visas. När man klickar på en accessoar ska björnen med den accessoaren väljas. Om man redan har valt en björn ska den björnens accessoar vara grå och inte kunna väljas i pratbubblan när man väljer en till björn.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U12](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u12---f%C3%B6rst%C3%A5-vad-meny-knappar-betyder), [U13](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u13---skilja-mellan-olika-bj%C3%B6rnar-och-soffor)|[TS:1 TF:10](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:11](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:12](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:13](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:14](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:15](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:19](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy)|Implementerat|

## Krav U3 - Välja en soffa att spela med (2, 3 eller 4 platser)
###Beskrivning 
Det ska finnas en cirkel med en soffa i och två pilar. Genom att använda pilarna ska användaren kunna bläddra mellan tre olika soffor; en tvåsits-, en tresits- och en fyrsitssoffa.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U12](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u12---f%C3%B6rst%C3%A5-vad-meny-knappar-betyder), [U13](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u13---skilja-mellan-olika-bj%C3%B6rnar-och-soffor)|[TS:1 TF:6](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:7](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:8](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:9](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy)|Implementerat|

## Krav U4 - Avsluta en spelomgång
###Beskrivning 
Det ska finnas en "Hem"-knapp på spelplanen och på resultatsidan. Om man klickar på den ska den pågående spelomgången avslutas och man ska tas tillbaka till menyn där man kan välja ett nytt antal björnar och en ny soffa och starta en ny spelomgång. 

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U2](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u2---v%C3%A4lja-antal-bj%C3%B6rnar-att-spela-med-2-4-st), [U3](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u3---v%C3%A4lja-en-soffa-att-spela-med-2-3-eller-4-platser), [U12](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u12---f%C3%B6rst%C3%A5-vad-meny-knappar-betyder)|[TS:1 TF:1](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:3](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:5](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:5 TF:6](https://github.com/OskarKlintrot/1dv411-project/wiki/TS5-Resultatvyn)|Implementerat|

## Krav U5 - Placera en björn på soffan under en spelomgång
###Beskrivning 
De björnar som man har valt att spela med ska synas i nedre vänstra kanten. Man ska kunna dra en björn därifrån till soffan för att placera den på någon av soffkuddarna. När man har placerat en björn ska en platshållare finnas i nedre vänstra kanten för den utplacerade björnen.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U2](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u2---v%C3%A4lja-antal-bj%C3%B6rnar-att-spela-med-2-4-st), [U3](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u3---v%C3%A4lja-en-soffa-att-spela-med-2-3-eller-4-platser), [U12](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u12---f%C3%B6rst%C3%A5-vad-meny-knappar-betyder)|[TS:3 TF:2](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy), [TS:3 TF:3](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy)|Implementerat|

## Krav U6 - Ta bort en eller flera björnar från soffan under en spelomgång
###Beskrivning 
Man ska kunna flytta tillbaks en björn från soffan till platshållaren i nedre vänstra kanten. Det ska finnas en "Börja om"-knapp bredvid björnarna i nedre vänstra kanten. Om man klickar på den ska alla björnar i soffan flyttas tillbaks till sina platshållare.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U2](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u2---v%C3%A4lja-antal-bj%C3%B6rnar-att-spela-med-2-4-st), [U3](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u3---v%C3%A4lja-en-soffa-att-spela-med-2-3-eller-4-platser), [U5](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u5---placera-en-bj%C3%B6rn-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U12](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u12---f%C3%B6rst%C3%A5-vad-meny-knappar-betyder)|[TS:3 TF:4](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy)|Implementerat|

## Krav U7 - Spara en permutation (av björnar på soffan) under en spelomgång
###Beskrivning 
Det ska finnas en "Spara permutation"-knapp. Om man trycker på knappen och man inte redan har sparat permutationen ska permutationen sparas och visas i en lista över sparade permutationer till höger på skärmen. Om man redan har sparat permutationen ska den inte sparas en gång till, men den redan sparade permutationen ska markeras med en röd bakgrund. Det ska inte gå att spara en permutation förrän soffan är fullsatt och/eller alla björnar är utplacerade. När alla permutationer hittats ska man omdirigeras till resultatvyn.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U2](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u2---v%C3%A4lja-antal-bj%C3%B6rnar-att-spela-med-2-4-st), [U3](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u3---v%C3%A4lja-en-soffa-att-spela-med-2-3-eller-4-platser), [U5](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u5---placera-en-bj%C3%B6rn-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U12](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u12---f%C3%B6rst%C3%A5-vad-meny-knappar-betyder), [U13](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u13---skilja-mellan-olika-bj%C3%B6rnar-och-soffor)|[TS:3 TF:5](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy), [TS:3 TF:6](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy), [TS:3 TF:8](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy), [TS:3 TF:9](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy), [TS:3 TF:10](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy), [TS:3 TF:11](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy), [TS:4 TF:2](https://github.com/OskarKlintrot/1dv411-project/wiki/TS4-Sparade-permutationer-i-spelvyn), [TS:4 TF:3](https://github.com/OskarKlintrot/1dv411-project/wiki/TS4-Sparade-permutationer-i-spelvyn), [TS:4 TF:4](https://github.com/OskarKlintrot/1dv411-project/wiki/TS4-Sparade-permutationer-i-spelvyn), [TS:4 TF:8](https://github.com/OskarKlintrot/1dv411-project/wiki/TS4-Sparade-permutationer-i-spelvyn)|Implementerat|

## Krav U8 - Visa alla sparade permutationer
###Beskrivning 
Det ska finnas en knapp till vänster om listan över sparade permutationer. Om man klickar på knappen ska ett popup-fönster visas med alla de permutationer man har sparat. Det ska gå att stänga fönstret genom att klicka på krysset eller klicka utanför fönstret.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U2](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u2---v%C3%A4lja-antal-bj%C3%B6rnar-att-spela-med-2-4-st), [U3](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u3---v%C3%A4lja-en-soffa-att-spela-med-2-3-eller-4-platser), [U5](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u5---placera-en-bj%C3%B6rn-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U7](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u7---spara-en-permutation-av-bj%C3%B6rnar-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U12](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u12---f%C3%B6rst%C3%A5-vad-meny-knappar-betyder), [U13](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u13---skilja-mellan-olika-bj%C3%B6rnar-och-soffor)|[TS:3 TF:7](https://github.com/OskarKlintrot/1dv411-project/wiki/TS3-Spelvy), [TS:4 TF:5](https://github.com/OskarKlintrot/1dv411-project/wiki/TS4-Sparade-permutationer-i-spelvyn), [TS:4 TF:6](https://github.com/OskarKlintrot/1dv411-project/wiki/TS4-Sparade-permutationer-i-spelvyn), [TS:4 TF:7](https://github.com/OskarKlintrot/1dv411-project/wiki/TS4-Sparade-permutationer-i-spelvyn)|Implementerat|

## Krav U9 - Visa resultat
###Beskrivning 
Det ska finnas en "Visa resultat"-knapp. Om man trycker på knappen ska ens sparade permutationer visas tydligt, och de permutationer man inte hittade visas halvtransparent. Det ska visas med siffror hur många permutationer man hittade av hur många möjliga. Det ska också finnas en "Hem"-knapp och en "Fortsätt spelomgång"-knapp. Om man trycker på "Fortsätt spelomgång"-knappen ska man tas tillbaka till spelplanen.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U2](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u2---v%C3%A4lja-antal-bj%C3%B6rnar-att-spela-med-2-4-st), [U3](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u3---v%C3%A4lja-en-soffa-att-spela-med-2-3-eller-4-platser), [U5](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u5---placera-en-bj%C3%B6rn-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U7](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u7---spara-en-permutation-av-bj%C3%B6rnar-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U12](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u12---f%C3%B6rst%C3%A5-vad-meny-knappar-betyder), [U13](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u13---skilja-mellan-olika-bj%C3%B6rnar-och-soffor)|[TS:5 TF:1](https://github.com/OskarKlintrot/1dv411-project/wiki/TS5-Resultatvyn), [TS:5 TF:2](https://github.com/OskarKlintrot/1dv411-project/wiki/TS5-Resultatvyn), [TS:5 TF:7](https://github.com/OskarKlintrot/1dv411-project/wiki/TS5-Resultatvyn)|Implementerat|

## Krav U10 - Ta en skärmdump
###Beskrivning 
När listan över sparade permutationer är expanderad ska en kameraknapp synas. Om man klickar på knappen ska en skärmdump över de sparade permutationerna tas.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Låg|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U2](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u2---v%C3%A4lja-antal-bj%C3%B6rnar-att-spela-med-2-4-st), [U3](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u3---v%C3%A4lja-en-soffa-att-spela-med-2-3-eller-4-platser), [U5](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u5---placera-en-bj%C3%B6rn-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U7](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u7---spara-en-permutation-av-bj%C3%B6rnar-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U8](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u8---visa-alla-sparade-permutationer)|Inga mappade testfall|Borttaget|

## Krav U11 - Visa information om applikationen
###Beskrivning 
Det ska finnas en "Visa information"-knapp på applikationens startsida. Om man klickar på den ska instruktioner för lärare om hur applikationen används samt annan information om applikationen visas.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Medel|1|Functional|[U1](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u1---starta-en-spelomg%C3%A5ng), [U2](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u2---v%C3%A4lja-antal-bj%C3%B6rnar-att-spela-med-2-4-st), [U3](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u3---v%C3%A4lja-en-soffa-att-spela-med-2-3-eller-4-platser), [U5](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u5---placera-en-bj%C3%B6rn-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U7](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u7---spara-en-permutation-av-bj%C3%B6rnar-p%C3%A5-soffan-under-en-spelomg%C3%A5ng), [U8](https://github.com/OskarKlintrot/1dv411-project/wiki/Kravspecifikation#krav-u8---visa-alla-sparade-permutationer)|[TS:1 TF:16](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:17](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy), [TS:1 TF:18](https://github.com/OskarKlintrot/1dv411-project/wiki/TS1-Startvy)|Implementerat|

## Krav U12 - Förstå vad meny-knappar betyder
###Beskrivning 
Man ska kunna förstå vad alla meny-knappar betyder även om man inte är läskunnig.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|4|Usability|Inga mappade beroenden|Inga mappade testfall|Implementerat|

## Krav U13 - Skilja mellan olika björnar och soffor
###Beskrivning 
Man ska kunna förstå vad alla meny-knappar betyder även om man inte är läskunnig.Man ska kunna se att alla björnar i spelomgången är olika genom att de har olika färger. Om man är färgblind ska man kunna skilja mellan björnarna genom att de har olika accessoarer (till exempel kan den gula björnen alltid ha en hatt, den blå björnen alltid ha glasögon etc.) 2-sits-, 3-sits-, och 4-sitssofforna ska vara tillräckligt olika för att det ska vara lätt att skilja mellan dem.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|1,4|Usability|Inga mappade beroenden|Inga mappade testfall|Implementerat|

## Krav U14 - Responsiv design
###Beskrivning 
Designen ska se bra ut på enheter med olika skärmstorlekar.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|2|Usability|Inga mappade beroenden|Inga mappade testfall|Delvis Implementerat|

## Krav U15 - Applikationen ska följa Karlstads Universitets grafiska profil
###Beskrivning 
Karlstad Universitets gula färger ska finnas i applikationen

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Medel|1|Plus|Inga mappade beroenden|Inga mappade testfall|Implementerat|

## Krav U16 - Namn på applikationen
###Beskrivning 
Applikationen kan ha ett engelskt namn, men ska inte leda till förvirringar om hur man stavar hos barn (till exempel sofa/soffa)

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Medel|1|Plus|Inga mappade beroenden|Inga mappade testfall|Implementerat|

## Krav U17 - Applikationen ska fungera som en webb-applikation på iPad, såväl online som offline
###Beskrivning 
Man ska kunna gå in på applikationens webbplats och använda den därifrån på en iPad. Applikationen ska även fungera i offline-läge.

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Hög|2,3|Supportability|Inga mappade beroenden|Inga mappade testfall|Implementerat|

## Krav U18 - Applikationen ska gå att publicera på App Store och fungera i offline-läge
###Beskrivning 
Applikationen ska kunna omvandlas till en native app med hjälp av Cordova, och appen ska fungera i offline-läge

|Prioritet|Hör till Baskrav|Typ|Beroende till andra uppg|Testfall|Status|
|---------|----------------|---|------------------------|--------|------|
|Låg|2|Supportability|Inga mappade beroenden|Inga mappade testfall|Implementerat|