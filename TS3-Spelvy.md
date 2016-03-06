# TS:3 Spelvy
## Testmiljöer
* iPAD
* iOS9

## Testfall:
### Testfallskod (TF:1): Visa spelvyn i början av spelomgång
**Krav**: U1, AF 3: Spela omgång

**Förkrav**: AF 1: Starta en spelomgång

**Indata**: Användaren anländer till spelvyn från startvyn.

**Utdata**: Spelvyn renderas ut på skärmen.

**Beskrivning**: Användaren anländer till spelvyn från startvyn. Appen renderar då ut spelvyn med ett startområde med tidigare valt antal björnar, en tom soffa med tidigare valt antal sittplatser, en knapp för att spara kombination, en knapp för att avsluta spelomgången/visa resultat, en knapp för att börja om, en knapp för att gå tillbaka till startvyn samt ett tomt område där sparade kombinationer senare listas.

**Efterkrav**: Spelvyn har renderats med data från redux state.

### Testfallskod (TF:2): Flytta en nalle till en tom plats på soffan
**Krav**: U5, AF 2: Spara kombination

**Förkrav**: TF:1

**Indata**: Användaren drar en nalle från startområdet till en soffplats

**Utdata**: Nallen tas bort från startområdet och renderas på soffplatsen.

**Beskrivning**: Användaren flyttar en nalle från startområdet och släpper den på en soffplats. Nallen tas då bort från startområdet och visas istället på soffplatsen där den släpptes.

**Efterkrav**: I redux state har nallens ID tagits bort från `state.game.bearsOnStart` och lagts till i `state.game.bearsOnSofa`.

### Testfallskod (TF:3): Flytta nallen till en redan upptagen soffplats
**Krav**: U5, AF 2: Spara kombination

**Förkrav**: TF:2

**Indata**: Användaren drar en till nalle till samma plats som i TF:2 och släpper

**Utdata**: Nallen som blir dragen byter plats med nallen på soffan. Nallen som tidigare satt i soffan hamnar i startområdet.

**Beskrivning**: När användaren släpper en nalle på en redan upptagen plats så byter nallarna plats.

**Efterkrav**: I redux state har nallarnas IDn bytt plats i `state.game.bearsOnSofa` respektive `state.game.bearsOnStart`

### Testfallskod (TF:4): Flytta nallen till startområdet från soffan
**Krav**: U6, AF 2: Spara kombination

**Förkrav**: TF:2

**Indata**: Användaren drar nallen som placerats på soffan till en plats i startområdet.

**Utdata**: Nallen försvinner från soffan och rendereras i startområdet.

**Beskrivning**: Användaren flyttar en nalle från soffan och släpper den på en plats i startområdet. Nallen tas då bort från soffplatsen och visas istället på platsen i startområdet där den släpptes.

**Efterkrav**: I redux state har nallens ID tagits bort från `state.game.bearsOnSofa`och lagts till i `state.game.bearsOnStart`.



### Testfallskod (TF:5): Spara kombination

**Krav**: U7, AF 2: Spara kombination

**Förkrav**: Det sitter björnar på alla platser i soffan.

**Indata**: Användaren klickar på knappen för att spara kombination

**Utdata**: Kombinationen lagras i staten och spelplanen nollställs

**Beskrivning**: Användaren sparar en giltig kombination.

**Efterkrav**: Kombinationen sparas i `state.game.savedPermutations`, `state.game.bearsOnSofa` töms och `state.game.bearsOnStart` får samma värde som senaste kombinationen.

### Testfallskod (TF:6): Det går inte att spara kombination om soffan inte är full
**Krav**: U7, AF 2: Spara kombination

**Förkrav**: Soffan på spelplanen har lediga platser.

**Indata**: Användaren klickar på knappen för att spara kombination

**Utdata**: Systemet avbryter sparningen och varnar om att kombinationen redan sparats en gång.

**Beskrivning**: Användaren försöker spara en kombination fastän soffan inte är full.

**Efterkrav**: Användaren meddelas visuellt om att den nuvarande kombinationen är ogiltig.

### Testfallskod (TF:7): Sparade kombinationslistan uppdateras vid sparning av kombination
**Krav**: U8(, Y, Z) (Om testfallet är kopplat till ett användarfall, kopiera vad som står på användarfallet ang. krav. Testfallet MÅSTE vara kopplat till ett krav)

**Förkrav**: Förkrav eller speciell konfiguration av testmiljön. Vad för saker behöver ha hänt innan testfallet är relevant?

**Indata**: Referens till användarfall och steg i användarfallet (Användarfall: Steg X). Alternativt, om det inte finns något steg som matchar, en kort beskrivning av vad användaren gör.

**Utdata**: Vad förväntas applikationen göra när ovanstående indata skickas in i applikationen?

**Beskrivning**: En scenario beskrivning av testfallet

**Efterkrav**: Exakt vad som förväntas ha hänt/ändrats när testfallen är över. Detta inkluderar redux state data. Inkludera inte saker så som "... med en knapp som går att trycka på för att ...", detta hör till separata testfall.

### Testfallskod (TF:8): Det går inte att spara samma kombination två gånger
**Krav**: U7(, Y, Z) (Om testfallet är kopplat till ett användarfall, kopiera vad som står på användarfallet ang. krav. Testfallet MÅSTE vara kopplat till ett krav)

**Förkrav**: Förkrav eller speciell konfiguration av testmiljön. Vad för saker behöver ha hänt innan testfallet är relevant?

**Indata**: Referens till användarfall och steg i användarfallet (Användarfall: Steg X). Alternativt, om det inte finns något steg som matchar, en kort beskrivning av vad användaren gör.

**Utdata**: Vad förväntas applikationen göra när ovanstående indata skickas in i applikationen?

**Beskrivning**: En scenario beskrivning av testfallet

**Efterkrav**: Exakt vad som förväntas ha hänt/ändrats när testfallen är över. Detta inkluderar redux state data. Inkludera inte saker så som "... med en knapp som går att trycka på för att ...", detta hör till separata testfall.
