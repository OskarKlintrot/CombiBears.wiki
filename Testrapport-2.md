# Testrapport
**Datum:** 2016-02-23

**Version av system:** v0.02A

**Testspecifikationer:** TS:1, TS:2

**Testmiljö:** Google Chrome

**Testare:** Daniel Vedin

## Tester
### TS:1: Startvyn
#### TF:1: Visa startvyn
**Status:** Pass

**Kommentar:**
* Nallarna är inte rätt positionerade med CSS.

***
#### TF:2: Soffan med två sitsar är vald normalt.
**Status:** Pass

***
#### TF:3: Soffan är den samma efter spel.
**Status:** Unknown

**Kommentar:**
* Då man inte kan spela ett spel än, går inte det här att testa.

***
#### TF:4: Två björnar är färglagda normalt.
**Status:** Pass

***
#### TF:5: Björnarna är dom samma efter spel.
**Status:** Unknown

**Kommentar:**
* Då man inte kan spela ett spel än, går inte det här att testa.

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
**Status:** Fail

**Kommentar:**
* Det går inte att stänga fönstret genom att klicka utanför fönstret.
* Det går däremot att stänga fönstret genom att klicka på nallen som äger fönstret.

***
#### TF:12: Välj färg på björn
**Status:** Fail

**Kommentar:**
* Funktionen är inte implementerad ännu.

***
#### TF:13: Man kan inte välja en färg som redan är vald för en björn
**Status:** Fail

**Kommentar:**
* Funktionen är inte implementerad ännu.

***
#### TF:14: Ta bort färg från björn
**Status:** Fail

**Kommentar:**
* Funktionen är inte implementerad ännu.

***
#### TF:15: Det går inte att ta bort färg från en björn om det bara finns två färgade björnar.
**Status:** Fail

**Kommentar:**
* Funktionen är inte implementerad ännu.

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
**Status:** Fail

**Kommentar:**
* Det finns just nu ingen gräns på hur många färgpalett fönster som kan vara öppna på samma gång.

***
### TS:2: Vyn sparade permutationer
#### TF:1: Visa vyn Sparade permutationer
**Status:** Pass

***
#### TF:2: Minimera listan och återgå till spelvyn
**Status:** Unknown

**Kommentar:**
* Då man inte kan spela ett spel än, går inte det här att testa.

***

## Testanalys
Vi är fortfarande i ett tidigt stadium av applikationens byggnation. Jag personligen tycker dock att vi har hunnit med ett implementera en hel del, antagligen för att vi är en rätt stor arbetsgrupp. Det saknas dock många testfall. Till exempel så innehåller den här releasen en spelvy, men det finns inga testfall för spelvyn. Jag önskar också se fler testfall för vyn sparade permutationer. Här behövs till exempel testfall som "Det kan inte sparas dubletter av permutationer", "När tillräckligt många permutationer sparas så kan användaren scrolla listan" och liknande.
