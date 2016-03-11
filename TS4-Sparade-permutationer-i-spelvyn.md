# TS4: Sparade permutationer i spelvyn

## Testmiljöer
* iPad
* iOS9

## Testfall:


### TF:1 Spalten för sparade permutationer i spelvyn visas
**Krav**: 1, U1

**Förkrav**: Användaren har startat en spelomgång och har inte sparat någon permutation ännu.

**Indata**: -

**Utdata**: Spelvyns högra spalt, där de sparade permutationerna kommer att visas, har en genomskinlig vit bakgrund. Ikonen för att visa popup med sparade permutationer visas ej.

**Beskrivning**: Användaren anländer till spelvyn efter att ha startat en spelomgång. I spelvyn visas den spalt där sparade permutationer kommer placeras.

**Efterkrav**: -


### TF:2 Permutation som sparas läggs till i spalten för sparade permutationer
**Krav**: 1, U7

**Förkrav**: Användaren har en spelomgång igång.

**Indata**: Användaren trycker på knappen för att spara en permutation.

**Utdata**: Den permutation som sparats visas överst i listan.

**Beskrivning**: Användaren befinner sig i spelvyn och väljer att spara en permutation, genom att klicka på knappen för att spara. Permutationen som sparats visas sedan överst i spalten till höger.

**Efterkrav**: -

### TF:3 Senast sparad permutation visualiseras
**Krav**: 1, U7

**Förkrav**: Användaren har en spelomgång igång.

**Indata**: Användaren trycker på knappen för att spara en permutation.

**Utdata**: Den permutation som sparats markeras med en grön bakgrund. Den gröna bakgrunden försvinner efter två sekunder.

**Beskrivning**: Användaren befinner sig i spelvyn och väljer att spara en permutation, genom att klicka på knappen för att spara. Permutationen som sparats visas sedan överst i spalten till höger. Den permutation som senast sparats markeras med en grön bakgrund som försvinner efter två sekunder. Endast en permutation åt gången får ha en grön bakgrund. Om en grön bakgrund syns ska ingen röd bakgrund för att visualisera redan sparad permutation synas.

**Efterkrav**: -

### TF:4 Redan sparad permutation visualiseras
**Krav**: 1, U7

**Förkrav**: Användaren har en spelomgång igång och har sparat minst en permutation.

**Indata**: Användaren försöker spara en permutation som redan sparats genom att klicka på sparaknappen.

**Utdata**: Permutationen läggs inte till i listan igen. Den redan sparade permutationen får en röd bakgrund. Listan av sparade permutationer scrollas till den redan sparade permutationen.

**Beskrivning**: Användaren befinner sig i spelvyn och försöker spara en permutation som redan har sparats. Den redan sparade permutationen visas med en röd bakgrund och scrollas in i viewporten. Permutationen läggs inte till i listan igen. Den röda bakgrunden finns kvar ända tills användaren försöker spara en ny permutation. Endast en permutation åt gången får ha en röd bakgrund. Om en röd bakgrund syns ska ingen grön bakgrund för att visualisera senast sparad permutation synas.

**Efterkrav**: -

### TF:5 Visa sparade permutationer i ett fönster i spelvyn
**Krav**: 1, U8

**Förkrav**: Användaren har en spelomgång igång och har sparat minst en permutation.

**Indata**: Användaren klickar på ikonen för att öppna fönstret sparade permutationer.

**Utdata**: Sparade permutationer visas i ett fönster över spelvyn. Permutationerna är utplacerade i ordningen "senast sparad först" och listan läses från vänster till höger. Varje rad innehåller fyra permutationer vid stora och mellanstora skärmar. På mindre skärmar (mindre än 640 pixlar i bredd) visas de två och två. En knapp finns för att stänga fönstret.

**Beskrivning**: Användaren har sparat minst en permutation och klickar på ikonen för att visa samtliga sparade permutationer. En popup dyker upp, där samtliga sparade permutationer finns listade.

**Efterkrav**: -

### TF:6 Stänga fönstret för sparade permutationer genom att klicka på krysset
**Krav**: 1, U8

**Förkrav**: Användaren har valt att öppna fönstret med sparade permutationer (TF:3).

**Indata**: Användaren klickar på krysset för att stänga fönstret.

**Utdata**: Fönstret stängs. Spelvyn visas för användaren, där listan över sparade permutationer visas i högerspalten.

**Beskrivning**: Användaren har valt att visa samtliga sparade permutationer och klickar på krysset för att stänga popupen med sparade permutationer. Popupen stängs och användaren befinner sig åter i spelvyn.

**Efterkrav**: -

### TF:7 Stänga fönstret för sparade permutationer genom att klicka utanför fönstret
**Krav**: 1, U8

**Förkrav**: Användaren har valt att öppna fönstret med sparade permutationer (TF:3).

**Indata**: Användaren klickar utanför fönstret för att stänga det.

**Utdata**: Fönstret stängs. Spelvyn visas för användaren, där listan över sparade permutationer visas i högerspalten.

**Beskrivning**: Användaren har valt att visa samtliga sparade permutationer och klickar någonstans utanför popupen för att stänga popupen med sparade permutationer. Popupen stängs och användaren befinner sig åter i spelvyn.

**Efterkrav**: -  

### TF:8 När samtliga permutationer hittats omdirigeras användaren till resultatvyn
**Krav**: 1, U7

**Förkrav**: Användaren har en spelomgång igång.

**Indata**: Användaren sparar den sista möjliga permutationen.

**Utdata**: Användaren omdirigeras till resultatvyn.

**Beskrivning**: Användaren sparar den sista möjliga permutationen och omdirigeras då automatiskt till resultatvyn.

**Efterkrav**: -  
