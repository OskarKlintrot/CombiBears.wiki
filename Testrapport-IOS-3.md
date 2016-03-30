# Testrapport
**Datum:** 2016-03-24

**Version av system:** v1.0-beta

**Testspecifikationer:** TS:1, TS:3, TS:4, TS:5

**Testmiljö:** iPad 2 med iOS 7.0.6

**Testare:** Micael Persson

## Tester
### TS:1: Startvyn
#### TF:1: Visa startvyn
**Status:** Pass

***
#### TF:2: Soffan med två sitsar är vald normalt.
**Status:** Pass

***
#### TF:3: Soffan är den samma efter spel.
**Status:** Pass

***
#### TF:4: Två björnar är färglagda normalt.
**Status:** Pass

**Kommentar:**
Björnarna fungerar på samma sätt som soffan nu, att man bläddrar upp och ner för olika antal. 2 Björnar är dock standard från start.

***
#### TF:5: Björnarna är dom samma efter spel.
**Status:** Pass

***
#### TF:6: Välj större soffa
**Status:** Pass

***
#### TF:7: Kan inte välja större soffa om soffan har fyra platser
**Status:** Pass

***
#### TF:8: Välj mindre soffa
**Status:** Pass

***
#### TF:9: Kan inte välja mindre soffa om soffan har två platser
**Status:** Pass

***
#### TF:10: Visa färgpalett fönster
**Status:** Pass

***
#### TF:11: Stäng färgpalett fönstret
**Status:** Pass

***
#### TF:12: Välj färg på björn
**Status:** Pass

**Kommentar:**
Det fungerar att välja färg men det triggas även ett till event. Om färgpaletten t.ex. ligger över en annan björn så öppnas den färgpaletten efteråt.

***
#### TF:13: Man kan inte välja en färg som redan är vald för en björn
**Status:** Pass

***
#### TF:14: Ta bort färg från björn
**Status:** Fail

**Kommentar:**
Ej relevant längre eftersom vi bläddrar upp och ner för att ta bort björnar.

***
#### TF:15: Det går inte att ta bort färg från en björn om det bara finns två färgade björnar.
**Status:** Fail

**Kommentar:**
Ej relevant längre eftersom vi bläddrar upp och ner för att ta bort björnar.

***
#### TF:16: Öppna informationsrutan
**Status:** Pass

***
#### TF:17: Stäng informationsrutan med krysset
**Status:** Pass

***
#### TF:18: Stäng informationsrutan genom att klicka utanför rutan
**Status:** Pass

***
#### TF:19: Bara ett färgpalett fönster kan vara öppet åt gången
**Status:** Pass

***
### TS:3: Spelvyn
#### TF:1: Visa spelvyn i början av spelomgång
**Status:** Pass

***
#### TF:2: Flytta en nalle till en tom plats på soffan
**Status:** Pass

***
#### TF:3: Flytta nallen till en redan upptagen soffplats
**Status:** Pass

***
#### TF:4: Flytta nallen till startområdet från soffan
**Status:** Pass

***
#### TF:5: Spara permutation 
**Status:** Pass

***
#### TF:6: Det går inte att spara permutation om inte alla nallar använts
**Status:** Pass

***
#### TF:7: Sparade permutationslistan uppdateras vid sparning av permutation 
**Status:** Pass

***
#### TF:8: Det går inte att spara samma permutation två gånger
**Status:** Pass

***
#### TF:9: Omstartsknappen tömmer soffan
**Status:** Pass

***
#### TF:10: Spara en permutation med färre antal björnar än sittplatser i spelet
**Status:** Pass

***
#### TF:11: Spara en permutation med fler antal björnar än sittplatser i spelet
**Status:** Pass

***
### TS:4: Sparade permutationer i spelvyn
#### TF:1 Spalten för sparade permutationer i spelvyn visas
**Status:** Pass

***
#### TF:2 Permutation som sparas läggs till i spalten för sparade permutationer
**Status:** Pass

***
#### TF:3 Senast sparad permutation visualiseras
**Status:** Pass

***
#### TF:4 Redan sparad permutation visualiseras
**Status:** Pass

***
#### TF:5 Visa sparade permutationer i ett fönster i spelvyn
**Status:** Pass

***
#### TF:6 Stänga fönstret för sparade permutationer genom att klicka på krysset
**Status:** Pass

***
#### TF:7 Stänga fönstret för sparade permutationer genom att klicka utanför fönstret
**Status:** Pass

***
#### TF:8 När samtliga permutationer hittats omdirigeras användaren till resultatvyn
**Status:** Pass

***
### TS5: Resultatvyn
#### TF:1 Resultatvyn visas
**Status:** Pass

***
#### TF:2 Rendera ut en numerisk lista
**Status:** Pass

***
#### TF:3 Rendera ut hittade permutationer dynamiskt
**Status:** Fail

**Kommentar:**
Inte helt relevant testfall längre då vi alltid visar alla möjliga permutationer fast bara svagt färgade och genomskinliga.

***
#### TF:4 Knappar
**Status:** Fail

**Kommentar:**
Inte helt relevant testfall längre då vi alltid visar alla möjliga permutationer fast bara svagt färgade och genomskinliga.
***
#### TF:5 Rendera ut alla permutationer dynamiskt
**Status:** Fail

**Kommentar:**
Inte helt relevant testfall längre då vi alltid visar alla möjliga permutationer fast bara svagt färgade och genomskinliga.
***
#### TF:6 Nytt spel-knappen
**Status:** Pass

***
#### TF:7 Tillbaka till spelomgången
**Status:** Pass

***

## Testanalys
Applikationen ser ut att fungera som det är tänkt. Några testfall är inte relevanta längre och borde skrivas om.
