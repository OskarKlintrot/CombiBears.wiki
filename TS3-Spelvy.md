# TS:3 Spelvy
##Testmiljöer
* iPAD
* iOS9

## Testfall:
### Testfallskod (TF:X): Testfalls Titel
**Krav**: X(, Y, Z) (Om testfallet är kopplat till ett användarfall, kopiera vad som står på användarfallet ang. krav. Testfallet MÅSTE vara kopplat till ett krav)

**Förkrav**: Förkrav eller speciell konfiguration av testmiljön. Vad för saker behöver ha hänt innan testfallet är relevant?

**Indata**: Referens till användarfall och steg i användarfallet (Användarfall: Steg X). Alternativt, om det inte finns något steg som matchar, en kort beskrivning av vad användaren gör.

**Utdata**: Vad förväntas applikationen göra när ovanstående indata skickas in i applikationen?

**Beskrivning**: En scenario beskrivning av testfallet

**Efterkrav**: Exakt vad som förväntas ha hänt/ändrats när testfallen är över. Detta inkluderar redux state data. Inkludera inte saker så som "... med en knapp som går att trycka på för att ...", detta hör till separata testfall.

## Exempel
### TF:1 Visa startvyn
**Krav**: 1

**Förkrav**: Inga

**Indata**: Användaren anländer till startvyn.

**Utdata**: Startvyn renderas ut.

**Beskrivning**: Användaren anländer till startvyn på något sätt, till exempel genom att öppna appen. Appen renderar då ut startvyn bestående av en logotyp, en ruta med en fyr-sitsig soffa, en ruta med en fyra nallar, en startknapp samt en informations knapp.

**Efterkrav**: Alla startvyns komponenter har renderats ut till användaren.
