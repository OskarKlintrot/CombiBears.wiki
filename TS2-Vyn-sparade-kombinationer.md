# TS:2 Vyn sparade permutationer

**Denna vy har tagits bort från och med iteration 6. Se [TS4-Sparade-permutationer-i-spelvyn](TS4-Sparade-permutationer-i-spelvyn.md) **

## Testmiljöer
* iPad
* iOS9

## Testfall:

### TF:1 Visa vyn Sparade permutationer
**Krav**: 1, U8

**Förkrav**: Användaren har en spelomgång igång (FRÅGA: och har sparat minst en permutation?).

**Indata**: Användaren klickar på pilen för att maximera listan över sparade permutationer.

**Utdata**: Vyn Sparade permutationer visas.

**Beskrivning**: Användaren väljer att maximera listan över sparade permutationer, bestående av bilder på soffor med nallar i. Listan visas i helskärm.

**Efterkrav**: Vyn Sparade permutationer har renderats ut till användaren.

### TF:2 Minimera listan och återgå till spelvyn
**Krav**: 1, U8

**Förkrav**: Användaren har valt att expandera listan med sparade permutationer (TF:1).

**Indata**: Användaren klickar på pilen för att minimera listan.

**Utdata**: Spelvyn visas för användaren, där listan över sparade permutationer minimerats och visas i högerspalten.

**Beskrivning**: Användaren väljer att minimera listan över sparade permutationer, så att den visas i högerspalten i spelvyn.

**Efterkrav**: Spelvyn visas.  

### TF:3 Avsluta en pågående spelomgång från vyn Sparade permutationer
**Krav**: 1, U4

**Förkrav**: Användaren har valt att expandera listan med sparade permutationer (TF:1).

**Indata**: Användaren klickar på knappen "Ny soffa".

**Utdata**: Sparade permutationer raderas och startmenyn visas.

**Beskrivning**: Användaren klickar på "Ny soffa" för att avsluta den pågående spelomgången. Sparade permutationer raderas och startmenyn visas.

**Efterkrav**: Startmenyn visas.  

### TF:4 Visa resultat
**Krav**: 1, U9

**Förkrav**: Användaren har valt att expandera listan med sparade permutationer (TF:1).

**Indata**: Användaren klickar på knappen "Visa resultat".

**Utdata**: Resultatvyn visas.

**Beskrivning**: Användaren klickar på knappen "Visa resultat". Användarens sparade permutationer visas och en statusbar visar med siffror och antal rutor hur många permutationer som hittats av hur många möjliga. De permutationer som inte hittats visas som platshållare. Knapparna "Ny soffa" (avslutar den pågående spelomgången), "Visa lösning" och "Fortsätt spelomgång" visas.

**Efterkrav**: Resultatvyns samtliga komponenter har renderats ut till användaren.

### TF:5 Se de permutationer som sparats
**Krav**: 1, U8

**Förkrav**: Användaren har en spelomgång igång och har sparat minst en permutation.

**Indata**: TF:1

**Utdata**: Den/De permutationer som sparats visas för användaren i en lista i ordningen "senast först" där den senast sparade permutationen visas överst till vänster. Permutationerna återspeglar hur de såg ut när de sparades, d.v.s. björnarna sitter på rätt plats och den soffa som används i spelomgången visas.

**Beskrivning**: Se utdata (ska ändras!)

**Efterkrav**: -
