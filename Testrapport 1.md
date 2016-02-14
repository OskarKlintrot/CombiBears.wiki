# Testrapport
**Datum:** 2016-02-14

**Version av system:** v0.01A

**Testspecifikationer:** TS:1, TS:2

**Testmiljö:** Firefox, Google Chrome

**Testare:** Daniel Vedin

## Tester
### TS:1: Startvyn
#### TF:1: Visa startvyn
**Status:** Fail

**Kommentar:**
* Soffan färglägger inte de två sitsarna längst till vänster som standard
* Två av nallarna är inte färgade som standard
* Soffan renderas inte ut korrekt i Firefox, fungerar dock i Google Chrome

***
#### TF:2: Välj antal soffplatser
**Status:** Pass

***
#### TF:3: Visa color picker
**Status:** Fail

**Kommentar:**
* Ingen ruta ploppar upp när man trycker på en björn

***
#### TF:4: Stäng color picker
**Status:** Unknown

**Kommentar:**
* Det finns ingen color picker ruta att stänga ner.

***
#### TF:5: Öppna informationsrutan
**Status:** Pass

***
#### TF:6: Stäng informationsrutan
**Status:** Pass

***
### TS:2: Vyn sparade kombinationer
#### TF:1: Visa vyn Sparade kombinationer
**Status:** Pass

***
#### TF:2: Minimera listan och återgå till spelvyn
**Status:** Unknown

**Kommentar:**
* Ingen funktionalitet angående detta testfall är implementerat

***

## Testanalys
I detta första skede så är applikationen väldigt grundläggande och saknar stora delar av sin funktionalitet. På grund av hur arbetet i React fungerar så är detta inte heller ovanligt, då man först skapar en statisk bas att utgå från för att sedan lägga till funktionalitet.

Det som har testats är det som ligger i master 2016-02-14. Många branches ligger inte där än och har därför inte testats. Inga testfall har heller skrivits om dessa branches.
