# TS:3 Spelvy
## Testmiljöer
* iPAD
* iOS9

## Testfall:
### TF:1: Visa spelvyn i början av spelomgång
**Krav**: U1, AF 3: Spela omgång

**Förkrav**: AF 1: Starta en spelomgång

**Indata**: Användaren anländer till spelvyn från startvyn.

**Utdata**: Spelvyn renderas ut på skärmen.

**Beskrivning**: Användaren anländer till spelvyn från startvyn. Appen renderar då ut spelvyn med ett startområde med tidigare valt antal björnar, en tom soffa med tidigare valt antal sittplatser, en knapp för att spara kombination, en knapp för att avsluta spelomgången/visa resultat, en knapp för att börja om, en knapp för att gå tillbaka till startvyn samt ett tomt område där sparade kombinationer senare listas.

**Efterkrav**: Spelvyn har renderats med data från redux state.

### TF:2: Flytta en nalle till en tom plats på soffan
**Krav**: U5, AF 2: Spara kombination

**Förkrav**: TF:1

**Indata**: Användaren drar en nalle från startområdet till en soffplats

**Utdata**: Nallen tas bort från startområdet och renderas på soffplatsen.

**Beskrivning**: Användaren flyttar en nalle från startområdet och släpper den på en soffplats. Nallen tas då bort från startområdet och visas istället på soffplatsen där den släpptes.

**Efterkrav**: I redux state har nallens ID tagits bort från `state.game.bearsOnStart` och lagts till i `state.game.bearsOnSofa`.

### TF:3: Flytta nallen till en redan upptagen soffplats
**Krav**: U5, AF 2: Spara kombination

**Förkrav**: TF:2

**Indata**: Användaren drar en till nalle till samma plats som i TF:2 och släpper

**Utdata**: Nallen som blir dragen byter plats med nallen på soffan. Nallen som tidigare satt i soffan hamnar i den nallen som blev dragens startposition.

**Beskrivning**: När användaren släpper en nalle på en redan upptagen plats så byter nallarna plats.

**Efterkrav**: I redux state har nallarnas IDn bytt plats i `state.game.bearsOnSofa` respektive `state.game.bearsOnStart`

### TF:4: Flytta nallen till startområdet från soffan
**Krav**: U6, AF 2: Spara kombination

**Förkrav**: TF:2

**Indata**: Användaren drar nallen som placerats på soffan till en plats i startområdet.

**Utdata**: Nallen försvinner från soffan och rendereras i startområdet.

**Beskrivning**: Användaren flyttar en nalle från soffan och släpper den på en plats i startområdet. Nallen tas då bort från soffplatsen och visas istället på platsen i startområdet där den släpptes.

**Efterkrav**: I redux state har nallens ID tagits bort från `state.game.bearsOnSofa`och lagts till i `state.game.bearsOnStart`.

### TF:5: Spara kombination

**Krav**: U7, AF 2: Spara kombination

**Förkrav**: Det sitter björnar på alla platser i soffan.

**Indata**: Användaren klickar på knappen för att spara kombination

**Utdata**: Kombinationen lagras i staten och spelplanen nollställs

**Beskrivning**: Användaren sparar en giltig kombination.

**Efterkrav**: Kombinationen sparas i `state.game.savedPermutations`, `state.game.bearsOnSofa` töms och `state.game.bearsOnStart` får samma värde som senaste kombinationen.

### TF:6: Det går inte att spara kombination om inte alla nallar använts
**Krav**: U7, AF 2: Spara kombination

**Förkrav**: Alla nallar har inte placerats på en soffplats.

**Indata**: Användaren kan inte klicka på knappen för att spara kombination

**Utdata**: Ikonen för att spara kombinationen blir inte klickbar om inte alla nallarna sitter i soffan.

**Beskrivning**: Användaren försöker spara en kombination fastän alla nallar inte fått en plats.

**Efterkrav**: Användaren meddelas visuellt om att den nuvarande kombinationen är ogiltig.

### TF:7: Sparade kombinationslistan uppdateras vid sparning av kombination
**Krav**: U8, AF 2: Spara kombination

**Förkrav**: TF:5

**Indata**: Användaren klickar på knappen för att spara kombination.

**Utdata**: Den senaste sparade kombinationen renderas i listan med sparade kombinationer.

**Beskrivning**: När användaren sparar en giltig kombination ska den renderas i en lista med andra sparade kombinationer.

**Efterkrav**: Soffan har renderats i listan med sparade kombinationer.

### TF:8: Det går inte att spara samma kombination två gånger
**Krav**: U7, AF 2: Spara kombination

**Förkrav**: TF:5

**Indata**: Användaren klickar på knappen för att spara kombination. Den nuvarande kombinationen på soffan är samma som sparades i TF:5.

**Utdata**: Systemet avbryter sparningen och varnar om att kombinationen redan sparats en gång.

**Beskrivning**: Användaren försöker spara en kombination som redan sparats en gång.

**Efterkrav**: Användaren meddelas visuellt om att den nuvarande kombinationen redan sparats..

### TF:9: Omstartsknappen tömmer soffan
**Krav**: U7, AF 2: Spara kombination

**Förkrav**: TF:2

**Indata**: Användaren klickar på "Omstartsknappen".

**Utdata**: Soffan töms och björnarna renderas i startområdet i samma ordning om de satt i soffan.

**Beskrivning**: Användaren ska kunna tömma soffan och börja om utan att återställa spelet helt genom att t.ex. ladda om sidan.

**Efterkrav**: `state.game.bearsOnSofa` töms och `state.game.bearsOnStart` får samma värde som `state.game.bearsOnSofa` hade tidigare.

### TF:10: Spara en kombination med färre antal björnar än sittplatser i spelet
**Krav**: U7, AF 2: Spara kombination

**Förkrav**: Användaren har valt att spela med 3 björnar och en soffa med 4 sittplatser

**Indata**: Användaren placerar ut alla tillgängliga björnar på soffan och väljer att spara kombinationen.

**Utdata**: Kombinationen lagras i staten och spelplanen nollställs.

**Beskrivning**: Användaren ska kunna spela med färre björnar än sittplatser. Alla björnar måste användas för att fylla ut soffan så gott det går för att kunna spara.

**Efterkrav**: Kombinationen sparas i `state.game.savedPermutations`, `state.game.bearsOnSofa` töms och `state.game.bearsOnStart` får samma värde som senaste kombinationen.

### TF:11: Spara en kombination med fler antal björnar än sittplatser i spelet
**Krav**: U7, AF 2: Spara kombination

**Förkrav**: Användaren har valt att spela med 4 björnar och en soffa med 3 sittplatser.

**Indata**: Användaren placerar ut tre av björnarna och fyller där med alla platser i soffan och väljer att spara kombinationen.

**Utdata**: Kombinationen lagras i staten och spelplanen nollställs.

**Beskrivning**: Användaren ska kunna spela med fler björnar än sittplatser. Alla sittplatser måste fyllas med björnar för att kunna spara.

**Efterkrav**: Kombinationen sparas i `state.game.savedPermutations`, `state.game.bearsOnSofa` töms och `state.game.bearsOnStart` får samma värde som senaste kombinationen.
