# Testspecifikationskod (TS:X) Titel
## Testmiljöer
* Google Chrome

## Testfall:
### Testfallskod (TF:1): Visa spelvyn i början av spelomgång
**Krav**: 1, AF 3: Spela omgång

**Förkrav**: AF 1: Starta en spelomgång

**Indata**: Användaren anländer till spelvyn från startvyn.

**Utdata**: Spelvyn renderas ut på skärmen.

**Beskrivning**: Användaren anländer till spelvyn från startvyn. Appen renderar då ut spelvyn med ett startområde med tidigare valt antal björnar, en tom soffa med tidigare valt antal sittplatser, en knapp för att spara kombination, en knapp för att avsluta spelomgången/visa resultat, en knapp för att börja om, en knapp för att gå tillbaka till startvyn samt ett tomt område där sparade kombinationer senare listas.

**Efterkrav**: Spelvyn har renderats med data från redux state.

### Testfallskod (TF:2): Flytta en nalle till en tom plats på soffan
**Krav**: 1, AF 3: Spela omgång

**Förkrav**: TF:1

**Indata**: Användaren drar en nalle från startområdet till en soffplats

**Utdata**: Nallen tas bort från startområdet och renderas på soffplatsen.

**Beskrivning**: Användaren flyttar en nalle från startområdet och släpper den på en soffplats. Nallen tas då bort från startområdet och visas istället på soffplatsen där den släpptes.

**Efterkrav**: Redux state har uppdaterats med den nya informationen om nallens position.

### Testfallskod (TF:3): Flytta nallen till en redan upptagen soffplats
**Krav**: X(, Y, Z) (Om testfallet är kopplat till ett användarfall, kopiera vad som står på användarfallet ang. krav. Testfallet MÅSTE vara kopplat till ett krav)

**Förkrav**: Förkrav eller speciell konfiguration av testmiljön. Vad för saker behöver ha hänt innan testfallet är relevant?

**Indata**: Referens till användarfall och steg i användarfallet (Användarfall: Steg X). Alternativt, om det inte finns något steg som matchar, en kort beskrivning av vad användaren gör.

**Utdata**: Vad förväntas applikationen göra när ovanstående indata skickas in i applikationen?

**Beskrivning**: En scenario beskrivning av testfallet

**Efterkrav**: Exakt vad som förväntas ha hänt/ändrats när testfallen är över. Detta inkluderar redux state data. Inkludera inte saker så som "... med en knapp som går att trycka på för att ...", detta hör till separata testfall.

### Testfallskod (TF:4): Flytta nallen till startområdet från soffan
**Krav**: X(, Y, Z) (Om testfallet är kopplat till ett användarfall, kopiera vad som står på användarfallet ang. krav. Testfallet MÅSTE vara kopplat till ett krav)

**Förkrav**: Förkrav eller speciell konfiguration av testmiljön. Vad för saker behöver ha hänt innan testfallet är relevant?

**Indata**: Referens till användarfall och steg i användarfallet (Användarfall: Steg X). Alternativt, om det inte finns något steg som matchar, en kort beskrivning av vad användaren gör.

**Utdata**: Vad förväntas applikationen göra när ovanstående indata skickas in i applikationen?

**Beskrivning**: En scenario beskrivning av testfallet

**Efterkrav**: Exakt vad som förväntas ha hänt/ändrats när testfallen är över. Detta inkluderar redux state data. Inkludera inte saker så som "... med en knapp som går att trycka på för att ...", detta hör till separata testfall.

## Testfallskod (TF:5): Spara kombination
**Krav**: X(, Y, Z) (Om testfallet är kopplat till ett användarfall, kopiera vad som står på användarfallet ang. krav. Testfallet MÅSTE vara kopplat till ett krav)

**Förkrav**: Förkrav eller speciell konfiguration av testmiljön. Vad för saker behöver ha hänt innan testfallet är relevant?

**Indata**: Referens till användarfall och steg i användarfallet (Användarfall: Steg X). Alternativt, om det inte finns något steg som matchar, en kort beskrivning av vad användaren gör.

**Utdata**: Vad förväntas applikationen göra när ovanstående indata skickas in i applikationen?

**Beskrivning**: En scenario beskrivning av testfallet

**Efterkrav**: Exakt vad som förväntas ha hänt/ändrats när testfallen är över. Detta inkluderar redux state data. Inkludera inte saker så som "... med en knapp som går att trycka på för att ...", detta hör till separata testfall.

## Testfallskod (TF:6): Det går inte att spara kombination med nallar i startområdet
**Krav**: X(, Y, Z) (Om testfallet är kopplat till ett användarfall, kopiera vad som står på användarfallet ang. krav. Testfallet MÅSTE vara kopplat till ett krav)

**Förkrav**: Förkrav eller speciell konfiguration av testmiljön. Vad för saker behöver ha hänt innan testfallet är relevant?

**Indata**: Referens till användarfall och steg i användarfallet (Användarfall: Steg X). Alternativt, om det inte finns något steg som matchar, en kort beskrivning av vad användaren gör.

**Utdata**: Vad förväntas applikationen göra när ovanstående indata skickas in i applikationen?

**Beskrivning**: En scenario beskrivning av testfallet

**Efterkrav**: Exakt vad som förväntas ha hänt/ändrats när testfallen är över. Detta inkluderar redux state data. Inkludera inte saker så som "... med en knapp som går att trycka på för att ...", detta hör till separata testfall.

## Testfallskod (TF:7): Sparade kombinationslistan uppdateras vid sparning av kombination
**Krav**: X(, Y, Z) (Om testfallet är kopplat till ett användarfall, kopiera vad som står på användarfallet ang. krav. Testfallet MÅSTE vara kopplat till ett krav)

**Förkrav**: Förkrav eller speciell konfiguration av testmiljön. Vad för saker behöver ha hänt innan testfallet är relevant?

**Indata**: Referens till användarfall och steg i användarfallet (Användarfall: Steg X). Alternativt, om det inte finns något steg som matchar, en kort beskrivning av vad användaren gör.

**Utdata**: Vad förväntas applikationen göra när ovanstående indata skickas in i applikationen?

**Beskrivning**: En scenario beskrivning av testfallet

**Efterkrav**: Exakt vad som förväntas ha hänt/ändrats när testfallen är över. Detta inkluderar redux state data. Inkludera inte saker så som "... med en knapp som går att trycka på för att ...", detta hör till separata testfall.

## Testfallskod (TF:8): Det går inte att spara samma kombination två gånger
**Krav**: X(, Y, Z) (Om testfallet är kopplat till ett användarfall, kopiera vad som står på användarfallet ang. krav. Testfallet MÅSTE vara kopplat till ett krav)

**Förkrav**: Förkrav eller speciell konfiguration av testmiljön. Vad för saker behöver ha hänt innan testfallet är relevant?

**Indata**: Referens till användarfall och steg i användarfallet (Användarfall: Steg X). Alternativt, om det inte finns något steg som matchar, en kort beskrivning av vad användaren gör.

**Utdata**: Vad förväntas applikationen göra när ovanstående indata skickas in i applikationen?

**Beskrivning**: En scenario beskrivning av testfallet

**Efterkrav**: Exakt vad som förväntas ha hänt/ändrats när testfallen är över. Detta inkluderar redux state data. Inkludera inte saker så som "... med en knapp som går att trycka på för att ...", detta hör till separata testfall.
