[Kravspecifikation](https://docs.google.com/spreadsheets/d/1wGezwLxuIgTNCkU1yd6ybrBtiDapaQIkudNWbRwNrjw/edit?usp=sharing)


# Kravspecifikation

## Baskrav
1. I applikationen ska man kunna placera ut olikfärgade björnar i en soffa och när man slutat spela få reda på om man hittat alla olika sätt björnarna kan placeras i soffan på
2. Applikationen ska fungera på en iPad (och helst kunna laddas ner från App Store)
3. Applikationen ska fungera i offline-läge
4. Layouten ska vara barnvänlig (inga skriftliga instruktioner)


# Krav

## Krav 1
###Beskrivning 
På startsidan ska man kunna välja antal björnar och en soffa (U2, U3). När man har valt antal björnar och en soffa klickar användaren på en startknapp. Då ska applikationen räkna ut alla möjliga permutationer och visa spelplanen; en soffa i mitten och de björnar man valt att spela med i nedre vänstra kanten. En spalt, där sparade permutationer kommer att visas, ska synas i högerkanten.

|Prioritet|Uppgift|Hör till Baskrav|Typ|Beskrivning|Beroende till andra uppg|Testfall|Status|
|---------|-------|----------------|---|-----------|------------------------|--------|------|
|Hög|1 - Starta en spelomgång|1|Funcitonal|U2, U3, U12|TS:3 TF:1, TS:4 TF:1|Implementerat|

## Krav 2
###Beskrivning 
Det ska finnas en cirkel med två björnar i och två pilar. Användaren ska kunna bläddra mellan två, tre och fyra björnar genom att använda pilarna. När man klickar på en björn ska en pratbubbla med björnarnas accessoarer visas. När man klickar på en accessoar ska björnen med den accessoaren väljas. Om man redan har valt en björn ska den björnens accessoar vara grå och inte kunna väljas i pratbubblan när man väljer en till björn.

|Prioritet|Uppgift|Hör till Baskrav|Typ|Beskrivning|Beroende till andra uppg|Testfall|Status|
|---------|-------|----------------|---|-----------|------------------------|--------|------|
|Hög|U2 - Välja antal björnar att spela med (2-4 st)|1|Funcitonal|U1, U12, U13|TS:3 TF:1, TS:4 TF:1|Implementerat|