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

**Beskrivning**: Användaren väljer att maximera listan över sparade kombinationer, bestående av bilder på soffor med nallar i. Listan visas i helskärm. Utöver kombinationerna visas knapparna "Ny soffa" (avslutar den pågående spelomgången), "Visa resultat", samt en pil för att minimera listan så att den visas i högerspalten i spelvyn.

**Efterkrav**: Vyns samtliga komponenter har renderats ut till användaren.

### TF:2 Minimera listan och återgå till spelvyn
**Krav**: 1, U8

**Förkrav**: Användaren har valt att expandera listan med sparade kombinationer (TF:1).

**Indata**: Användaren klickar på pilen för att minimera listan.

**Utdata**: Spelvyn visas för användaren, där listan över sparade kombinationer minimerats och visas i högerspalten.

**Beskrivning**: Användaren väljer att minimera listan över sparade kombinationer, så att den visas i högerspalten i spelvyn.

**Efterkrav**: Spelvyn visas.  

### TF:3 Avsluta en pågående spelomgång från vyn Sparade kombinationer
**Krav**: 1, U4

**Förkrav**: Användaren har valt att expandera listan med sparade kombinationer (TF:1).

**Indata**: Användaren klickar på knappen "Ny soffa".

**Utdata**: Sparade kombinationer raderas och startmenyn visas.

**Beskrivning**: Användaren klickar på "Ny soffa" för att avsluta den pågående spelomgången. Sparade kombinationer raderas och startmenyn visas.

**Efterkrav**: Startmenyn visas.  

### TF:4 Visa resultat
**Krav**: 1, U9

**Förkrav**: Användaren har valt att expandera listan med sparade kombinationer (TF:1).

**Indata**: Användaren klickar på knappen "Visa resultat".

**Utdata**: Resultatvyn visas.

**Beskrivning**: Användaren klickar på knappen "Visa resultat". Användarens sparade kombinationer visas och en statusbar visar med siffror och antal rutor hur många kombinationer som hittats av hur många möjliga. De kombinationer som inte hittats visas som platshållare. Knapparna "Ny soffa" (avslutar den pågående spelomgången), "Visa lösning" och "Fortsätt spelomgång" visas.

**Efterkrav**: Resultatvyns samtliga komponenter har renderats ut till användaren.