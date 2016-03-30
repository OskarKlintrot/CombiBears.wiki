# Testrapport
**Datum:** 2016-03-14

**Version av system:** V.012B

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
**Status:** Fail

***
#### TF:4: Två björnar är färglagda normalt.
**Status:** Pass

***
#### TF:5: Björnarna är dom samma efter spel.
**Status:** Fail

***
#### TF:6: Välj större soffa
**Status:** Fail

***
#### TF:7: Kan inte välja större soffa om soffan har fyra platser
**Status:** Fail

***
#### TF:8: Välj mindre soffa
**Status:** Fail

***
#### TF:9: Kan inte välja mindre soffa om soffan har två platser
**Status:** Fail

***
#### TF:10: Visa färgpalett fönster
**Status:** Fail

***
#### TF:11: Stäng färgpalett fönstret
**Status:** Fail

***
#### TF:12: Välj färg på björn
**Status:** Fail

***
#### TF:13: Man kan inte välja en färg som redan är vald för en björn
**Status:** Fail

***
#### TF:14: Ta bort färg från björn
**Status:** Fail

***
#### TF:15: Det går inte att ta bort färg från en björn om det bara finns två färgade björnar.
**Status:** Fail

***
#### TF:16: Öppna informationsrutan
**Status:** Fail

***
#### TF:17: Stäng informationsrutan med krysset
**Status:** Fail

***
#### TF:18: Stäng informationsrutan genom att klicka utanför rutan
**Status:** Fail

***
#### TF:19: Bara ett färgpalett fönster kan vara öppet åt gången
**Status:** Fail

***
### TS:3: Spelvyn
#### TF:1: Visa spelvyn i början av spelomgång
**Status:** Fail

**Kommentar:**
* Björnarna renderas ut lodrätt i startområdet istället för vågrätt.

***
#### TF:2: Flytta en nalle till en tom plats på soffan
**Status:** Fail

**Kommentar:**
* Soffplatserna renderas ut lodrätt i startområdet istället för vågrätt.

***
#### TF:3: Flytta nallen till en redan upptagen soffplats
**Status:** Fail

***
#### TF:4: Flytta nallen till startområdet från soffan
**Status:** Fail

**Kommentar:**
* Går inte att ta tag i en nalle på soffan

***
#### TF:5: Spara kombination
**Status:** Fail

**Kommentar:**
* Om man listar ut vart sittplatserna är och drar nallar dit så går det att spara.

***
#### TF:6: Det går inte att spara kombination om inte alla nallar använts
**Status:** Fail

***
#### TF:7: Sparade kombinationslistan uppdateras vid sparning av kombination
**Status:** Fail

***
#### TF:8: Det går inte att spara samma kombination två gånger
**Status:** Fail

***
#### TF:9: Omstartsknappen tömmer soffan
**Status:** Fail

***
#### TF:10: Spara en kombination med färre antal björnar än sittplatser i spelet
**Status:** Fail

***
#### TF:11: Spara en kombination med fler antal björnar än sittplatser i spelet
**Status:** Fail

***
### TS:4: Sparade permutationer i spelvyn
#### TF:1 Spalten för sparade permutationer i spelvyn visas
**Status:** Fail

***
#### TF:2 Permutation som sparas läggs till i spalten för sparade permutationer
**Status:** Fail

***
#### TF:3 Senast sparad permutation visualiseras
**Status:** Fail

**Kommentar:**
* Den gröna markeringen försvinner aldrig.

***
#### TF:4 Redan sparad permutation visualiseras
**Status:** Fail

**Kommentar:**
* Den röda markeringen försvinner aldrig.

***
#### TF:5 Visa sparade permutationer i ett fönster i spelvyn
**Status:** Fail

***
#### TF:6 Stänga fönstret för sparade permutationer genom att klicka på krysset
**Status:** Fail

***
#### TF:7 Stänga fönstret för sparade permutationer genom att klicka utanför fönstret
**Status:** Fail

***
#### TF:8 När samtliga permutationer hittats omdirigeras användaren till resultatvyn
**Status:** Fail

***
### TS5: Resultatvyn
#### TF:1 Resultat vyn visas
**Status:** Fail

**Kommentar:**
* Endast bakgrunden renderas

***
#### TF:2 Resultat vyn visas
**Status:** Fail

**Kommentar:**
* Endast bakgrunden renderas

***
#### TF:3 Resultat vyn visas
**Status:** Fail

**Kommentar:**
* Endast bakgrunden renderas

***
#### TF:4 Resultat vyn visas
**Status:** Fail

**Kommentar:**
* Endast bakgrunden renderas

***
#### TF:5 Resultat vyn visas
**Status:** Fail

**Kommentar:**
* Endast bakgrunden renderas

***
#### TF:6 Resultat vyn visas
**Status:** Fail

**Kommentar:**
* Endast bakgrunden renderas

***
#### TF:7 Resultat vyn visas
**Status:** Fail

***

## Testanalys
Nästan inga tester går att uföra eftersom ingen av knapparna på startvyn fungerar så det går inte att komma vidare.
