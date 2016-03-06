# Testrapport
**Datum:** 2016-03-06

**Version av system:** v0.1B

**Testspecifikationer:** TS:1, TS:3, TS:4

**Testmiljö:** Google Chrome

**Testare:** Daniel Vedin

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

***
#### TF:13: Man kan inte välja en färg som redan är vald för en björn
**Status:** Pass

***
#### TF:14: Ta bort färg från björn
**Status:** Pass

***
#### TF:15: Det går inte att ta bort färg från en björn om det bara finns två färgade björnar.
**Status:** Pass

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
#### TF:5: Spara kombination
**Status:** Pass

***
#### TF:6: Det går inte att spara kombination om inte alla nallar använts
**Status:** Pass

***
#### TF:7: Sparade kombinationslistan uppdateras vid sparning av kombination
**Status:** Pass

***
#### TF:8: Det går inte att spara samma kombination två gånger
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
**Status:** Fail

**Kommentar:** Just nu är det alltid den fjärde sparade permutationer, uppifrån och ner, som markeras som redan sparad.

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

## Testanalys
Av olika anledningar så blev det ingen testrapport förra iterationen. Vi fick allihopa en inspirationsvåg och jobbade väldigt intensivt. Mycket ändras och det fanns helt enkelt inte något läge att skriva en testrapport.

Vi är i slutskedet av applikationens utveckling och det tycker jag syns på testfallen här ovan. En vy har fortfarande inte några testfall men förhoppningsvis så är den testad och klar nästa iteration.

TS:2 är inte längre aktuell då vyn har integrerats med spelvyn. TS:4 beskriver den här integrationen.
