# TS:1 Startvy
## Testmiljör
* Webbläsare: Firefox 44.0

## Testfall:

### TF:1 Visa startvyn
**Krav**: 1

**Förkrav**: Inga

**Indata**: Användaren anländer till startvyn.

**Utdata**: Startvyn renderas ut.

**Beskrivning**: Användaren anländer till startvyn på något sätt, till exempel genom att öppna appen. Appen renderar då ut startvyn bestående av en logotyp, en ruta med en soffa, en ruta med en fyra nallar, en startknapp samt en informations knapp.

**Efterkrav**: Alla startvyns komponenter har renderats ut till användaren.

### TF:2 Soffan med två sitsar är vald normalt.
**Krav**: 1

**Förkrav**: Inga

**Indata**: Användaren har precis anlänt till startvyn.

**Utdata**: Soffan som visas har två sitsar.

**Beskrivning**: Användaren anländer till startvyn på något sätt, till exempel genom att öppna appen. Som standard visas en soffa med två sitsar för användaren.

**Efterkrav**: Soffan som renderas ut har två sitsar.

### TF:3 Soffan är den samma efter spel.
**Krav**: 1

**Förkrav**: Användaren har precis haft ett spel igång som antingen är färdigt eller avbrutits.

**Indata**: Användaren har precis anlänt till startvyn från ett spel.

**Utdata**: Soffan som visas är samma som soffan i det senaste spelet.

**Beskrivning**: Användaren anländer till startvyn från ett pågående eller avslutat spel. Soffan som visas är samma soffa som användaren använde i sitt senaste spel.

**Efterkrav**: Soffan som renderas ut är den samma som den användaren använde i sitt förra spel.

### TF:4 Två björnar är färglagda normalt.
**Krav**: 1

**Förkrav**: Inga

**Indata**: Användaren har precis anlänt till startvyn.

**Utdata**: Två björnar är färglagda i två slumpvalt valda olika färger.

**Beskrivning**: Användaren anländer till startvyn på något sätt, till exempel genom att öppna appen. Som standard visas är två björnar färglagda i två slumpvalt valda olika färger.

**Efterkrav**: Två björnar är färglagda.

### TF:5 Björnarna är dom samma efter spel.
**Krav**: 1

**Förkrav**: Användaren har precis haft ett spel igång som antingen är färdigt eller avbrutits.

**Indata**: Användaren har precis anlänt till startvyn från ett spel.

**Utdata**: Björnarna som visas är dom samma som björnarna i det senaste spelet.

**Beskrivning**: Användaren anländer till startvyn från ett pågående eller avslutat spel. Björnarna som visas är de samma som användes i spelet.

**Efterkrav**: Björnarana som renderas ut är de samma som dom användaren använde i sitt förra spel.

### TF:6 Välj större soffa
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn.

**Indata**: Användaren trycker på pilen över soffan.

**Utdata**: En ny soffa med fler sittplatser syns.

**Beskrivning**: Över soffan finns en pil. Om användaren klickar på pilen ska en större soffa än den gamla renderas med en mer sittplats.

**Efterkrav**: En pil finns över soffan som, om man trycker på den, renderar ut en större soffa än den soffan som redan är renderad.

### TF:7 Kan inte välja större soffa om soffan har fyra platser
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn och har valt en soffa med fyra platser

**Indata**: Ingen.

**Utdata**: Ingen pil syns över soffan.

**Beskrivning**: När användaren har valt den största soffan med fyra sittplatser, så finns det ingen pil över soffan för att välja en större.

**Efterkrav**: Det finns ingen pil över soffan när den största soffan är vald.

### TF:8 Välj mindre soffa
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn.

**Indata**: Användaren trycker på pilen under soffan.

**Utdata**: En ny soffa med färre sittplatser syns.

**Beskrivning**: Under soffan finns en pil. Om användaren klickar på pilen ska en mindre soffa än den gamla renderas med en färre sittplats.

**Efterkrav**: En pil finns under soffan som, om man trycker på den, renderar ut en mindre soffa än den soffan som redan är renderad.

### TF:9 Kan inte välja mindre soffa om soffan har två platser
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn och har valt en soffa med två platser.

**Indata**: Ingen.

**Utdata**: Ingen pil syns under soffan.

**Beskrivning**: När användaren har valt den minsta soffan med två sittplatser, så finns det ingen pil under soffan för att välja en mindre.

**Efterkrav**: Det finns ingen pil under soffan när den minsta soffan är vald.

### TF:10 Visa färgpalett fönster
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn.

**Indata**: Användningsfall 2, steg 1.

**Utdata**: Ett färgpalett fönster visas.

**Beskrivning**: När användaren klickar på en björn ska en färgpalett fönster visas brevid björnen.

**Efterkrav**: En färgpalett visas bredvid björnen användaren klickat på.

### TF:11 Stäng färgpalett fönstret
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn och har ett färgpalett fönster öppet brevid en björn.

**Indata**: Användaren trycker utanför färgpalett fönstret.

**Utdata**: Färgpalett fönstret försvinner.

**Beskrivning**: För att stänga ett färgpalett fönster, utan att välja färg, så kan användaren trycka var som helst utanför färgpalett fönstret

**Efterkrav**: Färgpalett fönstret finns inte längre på skärmen. Ingen björn har bytt färg jämfört med vad för färg dom hade innan fönstret öppnades upp.

### TF:12 Välj färg på björn
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn och har ett färgpalett fönster öppet brevid en björn.

**Indata**: Användningsfall 2, steg 2

**Utdata**: Färgpalett fönstret försvinner och den valda björnen är nu i en annan färg.

**Beskrivning**: Genom att klicka på en färg i färgpalett fönstret så kan användaren ändra en björns färg.

**Efterkrav**: Färgpalett fönstret finns inte längre på skärmen. Den björn som valdes när färgpaletten öppnades är nu i samma färg som valdes av användaren.

### TF:13 Man kan inte välja en färg som redan är vald för en björn.
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn och har ett färgpalett fönster öppet brevid en björn.

**Indata**: Ingen.

**Utdata**: Färgpaletten renderar ett kryss över alla färger som björnar redan har. Dessa färger går inte att trycka på, tillskillnad från andra färger.

**Beskrivning**: Man kan inte välja färger som andra björnar redan har.

**Efterkrav**: Färger som finns på andra björnar går inte att välja i färgpalett fönstret. Dessa färger har dessutom ett kryss renderat ovanför dom.

### TF:14 Ta bort färg från björn
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn och har minst tre björnar färglagda.

**Indata**: Användarfall 2, alternativt scenario 3, steg 4.

**Utdata**: Den färglagda björnen blir färglös.

**Beskrivning**: När användaren trycker på en björn som redan är färglagd, så tas färgen på björnen bort och björnen blir färglös.

**Efterkrav**: Den färglagda björnen som tryckts på är färglös.

### TF:15 Det går inte att ta bort färg från en björn om det bara finns två färgade björnar.
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn och har två björnar färglagda.

**Indata**: Användarfall 2, alternativt scenario 3, steg 4.

**Utdata**: Ett färgpalett fönster renderas bredvid björnen.

**Beskrivning**: Om bara två björnar är färglagda när användaren trycker på en björn som är färglagd, så visas ett färgpalett fönster brevid den björnen istället för att den tappar sin färg och blir färglös.

**Efterkrav**: Den färglagda björnen som tryckts på behåller sin färg. Ett färgpalett fönster renderas bredvid björnen.

### TF:16 Öppna informationsrutan
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn.

**Indata**: Användaren trycker på informationsknappen.

**Utdata**: En ruta med information renderas.

**Beskrivning**: En användare kan se information om appen genom att trycka på informationsknappen.

**Efterkrav**: En ruta med information om appen renderas till användaren.

### TF:17 Stäng informationsrutan med krysset
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn och har informationsrutan öppen.

**Indata**: Användaren trycker på krysset i informationsrutans översta högra hörn.

**Utdata**: Rutan med information försvinner.

**Beskrivning**: För att stänga informationsrutan så kan användaren använda krysset i översta högra hörnet av informationsrutan.

**Efterkrav**: Rutan med information försvinner.

### TF:18 Stäng informationsrutan genom att klicka utanför rutan
**Krav**: 1

**Förkrav**: Användaren befinner sig i startvyn och har informationsrutan öppen.

**Indata**: Användaren trycker utanför informationsrutan.

**Utdata**: Rutan med information försvinner.

**Beskrivning**: För att stänga informationsrutan så kan användaren trycka utanför informationsrutan.

**Efterkrav**: Rutan med information försvinner.

### TF:19 Bara ett färgpalett fönster kan vara öppet åt gången
**Krav**: 1

**Förkrav**: Användaren har ett färgpalett fönster öppet.

**Indata**: Användaren försöker öppna ännu ett färgpalett fönster.

**Utdata**: Det första färgpalett fönstret försvinner och ett nytt fönster öppnas.

**Beskrivning**: Bara ett färgpalett fönster kan vara öppet åt gången. Om användaren försöker öppna ett till fönster så stänger sig det första fönstret och ett annat öppnas.

**Efterkrav**: Det första färgpalett fönstret har försvunnit och ett annat färgpalett fönster har öppnats.
