# TS:1 Vyn sparade kombinationer

## Testmiljöer
* Firefox Developer Edition, 46.0a2

## Testfall:

### TF:1 Visa vyn Sparade kombinationer
Krav 1, U8

Användningsfall: 8

Användaren har sparat minst en kombination (U7).

Indata:
* U7
* Användaren klickar på pilen för att visa sparade kombinationer.

Utdata:
* Listan över sparade kombinationer expanderas från höger till vänster.
* Aktörens alla sparade kombinationer visas i en minimerbar lista.
* En knapp som kan dras åt höger för att minimera listan igen visas till vänster.


* Steg 1: Användningsfall 8
* Steg 2: En vy renderas ut för användaren bestående av en lista med sparade kombinationer, samt ikoner för Ny soffa, Visa resultat och en pil för att minimera listan.
   * Steg 2.1: Om användaren valt att spela med fler nallar än sittplatser i soffan, visas icke utplacerade nallar till höger om soffan.
   * Steg 2.2: Om användaren valt att spela med färre nallar än sittplatser i soffan, visas en eller två tomma soffplatser.

Efterkrav: Inga.

### TF:2 Minimera listan och återgå till spelvyn
Krav 1, U8

Användningsfall: 8

Användaren har valt att expandera listan med sparade kombinationer (TF:1).

Indata: Användaren klickar på pilen för att minimera listan och återgå till spelvyn.

Utdata: Listan minimeras och spelvyn visas för användaren.

* Steg 1: TF:1
* Steg 2: Användaren klickar på pilen till vänster för att minimera listan.
* Steg 3: Listan minimeras och spelvyn visas för användaren.
