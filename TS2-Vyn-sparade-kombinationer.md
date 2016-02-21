# TS:2 Vyn sparade kombinationer

## Testmiljöer
* iPad
* iOS9

## Testfall:

### TF:1 Visa vyn Sparade kombinationer
**Krav**: 1, U8

**Förkrav**: Användaren har en spelomgång igång (FRÅGA: och har sparat minst en kombination?).

**Indata**: Användaren klickar på pilen för att maximera listan över sparade kombinationer.

**Utdata**: Vyn för sparade kombinationer visas.

**Beskrivning**: Användaren väljer att maximera listan över sparade kombinationer, bestående av bilder på soffor med nallar i. Listan visas i helskärm. Utöver kombinationerna visas knapparna "Ny soffa" (startar en ny spelomgång), "Visa resultat", samt en pil för att minimera listan så att den visas i högerspalten i spelvyn.

**Efterkrav**: Vyns samtliga komponenter har renderats ut till användaren.

### TF:2 Minimera listan och återgå till spelvyn
**Krav**: 1, U8

**Förkrav**: Användaren har valt att expandera listan med sparade kombinationer (TF:1).

**Indata**: Användaren klickar på pilen för att minimera listan.

**Utdata**: Spelvyn visas för användaren, där listan över sparade kombinationer minimerats och visas i högerspalten.

**Beskrivning**: Användaren väljer att minimera listan över sparade kombinationer, så att den visas i högerspalten i spelvyn.

**Efterkrav**: Spelvyn visas.
