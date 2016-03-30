## Analyser av föregående iteration

### Projektledare
Denna veckan har vi börjat få till viss interaktivitet i applikationen. Både startvyn och spelvyn har kopplats till Redux, även om inte all funktionalitet finns på plats än. Vi har även gått igenom och städat upp i koden, css:en och dokumentationen.

### Tekniskt ansvariga
Det finns nu väldigt basic drag and drop funktionalitet i spelvyn. Vi kan nog också konstatera att risken med att drag and drop inte funkar är undanröjd. Vi har provat att bygga till en iOS-app med cordova samt testat i emulatorn och det ser ut att funka hyfsat. Nästa vecka får vi ta fram testfall m.m. så vi kan dokumentera att allt funkar.

### Kund-/kravansvariga
De första statiska vyerna visades för kunden under ett kort möte måndagen den 15 februari, och hon verkade nöjd. Under torsdagen den 18 februari klargjorde kunden att de björnar som inte får plats i soffan när man har valt fler björnar än soffplatser inte behöver synas bredvid soffan i listan över sparade kombinationer (egentligen permutationer), och att om man har 4 björnar och 2 soffplatser ska kunna få ut 12 permutationer.

### Testansvariga
Vi har reviderat hur testfall ska skrivas. Det innebär mindre men fler testfall vilket gör det tydligare vad varje testfall faktiskt testar och vad man kanske har glömt att skriva testfall om. Testrapport 2 kommer skrivas tidigt den här iterationen.

## Mål med kommande iteration

  - Implementera tillräckligt med funktionalitet för att få ett flöde genom applikationen, både med avseende på användaren och staten
  - Jobba med layouten, skapa ett enhetligt utseende och placera ut komponenterna på rätt positioner i applikationen
  - Testa applikationen på en riktig iPad
  - Arbeta vidare med grafiken, framförallt med ikoner, nallar och bakgrundsbilden
  - Göra klart referentgranskningen och ta hand om feedbacken vi får

## Tidsrapportering

### Ingela Bladh    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte|Avslutat|3:00|3:30|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Daily Scrum|Avslutat|1:00|1:00|
|    |Kolla över layouten, använd Foundation vid behov|Pågående|1:30|7:00|
|    |Inline CSS|Avslutat|2:00|0:45|
|    |Refaktorera alla komponenter till Stateless Functions|Avslutat|2:00|0:30|
|    |Revidera testfall - Användare/System|Avslutat|1:00|0:30|
|    |Kundmöte|Avslutat|0:30|0:15|
|    |Presentation Elaboration (förbereda/sätta sig in i React/Redux-flödet)|Avslutat|4:00|8:00|
|    |Kravlista|Avslutat|2:30|1:15|
|    |Permutationer/kombinatorik|Ej påbörjat|1:00| |
|    |Lyssna på presentationer Elaboration|Avslutat| |2:15|
|    |Lägga upp info om kundmöten på wikin på GitHub|Avslutat| |0:45|
|…|…|…|…|…|
|    |Summa| |19:00|26:15|
|    |Tid sedan föregående iteration| | |60:45|
|    |Tid totalt i projektet| | |87:00|

### Oskar Klintrot    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Avslutat|4:00|4:45|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Daily Scrum|Avslutat|1:00|1:00|
|    |Refaktorera alla komponenter till Stateless Functions|Avslutat|0:30|1:00|
|    |Revidera testfall - Användare/System|Avslutat|1:00|0:45|
|    |Permutationer/kombinatorik|Avslutat|3:00|3:45|
|    |Välja soffa - antal sitsar i startvyn|Avslutat|3:00|2:45|
|    |Arkitektur - Design Diagram|Avslutat|2:00|3:00|
|    |Merge to Master|Avslutat|1:00|1:30|
|    |Presentation|Avslutat|0:00|3:00|
|    |Uppdatera dokumentationen efter Tobias feedback|Avslutat|0:00|1:30|
|    |Gemensamma komponenter|Ej påbörjat|2:00|0:00|
|…|…|…|…|…|
|    |Summa| |18:00|23:30|
|    |Tid sedan föregående iteration| | |72:00|
|    |Tid totalt i projektet| | |95:30|

### Micael Persson    
|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Avslutat|3:00|3:30|
|    |Handledarmöte|Avslutat|0:30|0:45|
|    |Daily Scrum|Avslutat|1:00|1:00|
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00|0:00|
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00|0:00|
|    |Implementera React drag'n'drop i en ny spelvy|Avslutat|12:30|17:45|
|    |Testa på iPad|Avslutat|0:00|0:30|
|    |Administration|Avslutat|0:30|0:30|
|…|…|…|…|…|
|    |Summa| |20:30|24:00|
|    |Tid sedan föregående iteration| | |59:30|
|    |Tid totalt i projektet| | |83:30|


### Johnny Pesola    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Avslutat|3:00|3:30|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Daily Scrum|Avslutat|1:00|1:00|
|    |Fixa master branchen|Avslutat|1:00|1:30|
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00|0:00|
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00|0:00|
|    |Administration|Avslutat|1:00|0:45|
|    |Implementera React drag'n'drop i en ny spelvy|Pågående|12:30|18:15|
|…|…|…|…|…|
|    |Summa| |21:00|25:30|
|    |Tid sedan föregående iteration| | |56:00|
|    |Tid totalt i projektet| | |81:30|


### Carolina Skov Pedersen (Bortrest + Sjuk)   

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte 1|Avslutat|2:00|0:00|
|    |Daily Scrum|Ej påbörjat|1:00|0:00|
|    |Kolla över layouten, använd Foundation vid behov|Ej påbörjat|1:30|0:00|
|    |Inline CSS|Ej påbörjat|2:00|0:00|
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00|0:00|
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00|0:00|
|    |Bakgrundsbild|Ej påbörjat|3:00|2:00|
|    |Statisk resultatvy|Ej påbörjat|6:00|0:00|
|    |Grundnalle - Objektgrafik i Illustrator|Ej påbörjat|4:00|2:00|
|…|…|…|…|…|
|    |Summa| |20:30|4:00|
|    |Tid sedan föregående iteration| | |45:00|
|    |Tid totalt i projektet| | |49:00|


### Daniel Vedin    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte 1|Avslutat|2:00|2:00|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Daily Scrum|Avslutat|1:00|1:00|
|    |Administration|Avslutat|0:30|0:30|
|    |Kolla över layouten, använd Foundation vid behov|Ej påbörjat|1:30|0:00|
|    |Refaktorera alla komponenter till Stateless Functions|Avslutat|2:00|2:00|
|    |Revidera testfall - Användare/System|Avslutat|1:00|3:00|
|    |Revidera användarfallen - Användare/System|Avslutat|4:00|4:45|
|    |Statisk startvy|Avslutat|4:00|4:00|
|    |Presentation Elaboration|Avslutat|4:00|6:00|
|    |Lyssna på presentationer|Avslutat|2:30|2:30|
|…|…|…|…|…|
|    |Summa| |23:00|26:15|
|    |Tid sedan föregående iteration| | |47:30|
|    |Tid totalt i projektet| | |72:45|


### Marco Villegas Tello    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Avslutat|3:00|3:30|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Kolla över layouten, använd Foundation vid behov|På gång|1:30|30|
|    |Inline CSS||2:00|0:00|
|    |Refaktorera alla komponenter till Stateless Functions|På gång|2:00|0:30|
|    |Revidera testfall - Användare/System|På gång|1:00|0:30|
|    |Kravlista|Avslutat|1:00|0:30|
|    |Statisk resultatvy - Visa lösningar|Avslutat|5:00 |10:00|
|    |Statisk resultatvy - Dolda lösningar|Avslutat| 4:00|5:00|
|…|…|…|…|…|
|    |Summa| |20:00|21:00|
|    |Tid sedan föregående iteration| | |69:00|
|    |Tid totalt i projektet| | |90:00|


### Lisa Westlund   

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Avslutat|4:00|4:15|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Daily Scrum|Avslutat|1:00|1:00|
|    |Kolla över layouten, använd Foundation vid behov|Pågående|1:30|6:15|
|    |Inline CSS|Avslutat|2:00|0:45|
|    |Refaktorera alla komponenter till Stateless Functions|Avslutat|2:00|0:30|
|    |Revidera testfall - Användare/System|Avslutat|1:00|0:30|
|    |Revidera användarfallen - Användare/System|Avslutat|4:00|4:30|
|    |Revidera risklistan, gå över sannolikhet/konsekvens|Avslutat|0:30|0:45|
|    |Soffor - Objektgrafik i Illustrator|Pågående|3:30|6:15|
|    |Kolla på presentationer för Elaboration|Avslutat|0:00|2:30|
|    |Uppdatera dokument utifrån feedback|Avslutat|0:00|1:15|
|…|…|…|…|…|
|    |Summa| |20:00|29:00 |
|    |Tid sedan föregående iteration| | |70:00|
|    |Tid totalt i projektet| | |99:00|

### Burn down chart

![Burn down chart](pics/BurnDownCharts/4.png)

## Iterationsplanering

### Ingela Bladh

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|2:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Administration|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Kundmöte|Ej påbörjat|0:30| |
|    |Sparade permutationsvyn: Lägg till länkar till de andra vyerna|Ej påbörjat|0:30| |
|    |Sparade permutationsvyn: Hämta sparade permutationer från Redux Store och rendera ut dynamiskt|Ej påbörjat|5:00| |
|    |Spelvyn: Lägg till ikoner och länkar till andra vyer|Ej påbörjat|3:00| |
|    |Feedback från referentgranskning|Ej påbörjat|2:00| |
|    |Skapa en gemensam soffa-komponent|Ej påbörjat|5:00| |
|    |Testfall|Ej påbörjat|1:00| |
|…|…|…|…|…|
|    |Summa| |21:00| |
|    |Tid sedan föregående iteration| | |87:00|
|    |Tid totalt i projektet| | |87:00|

### Oskar Klintrot

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|3:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Administration|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Datastruktur: Hur ska björnarna representeras?|Ej påbörjat|2:00| |
|    |Skapa en gemensam komponent för att rendera ut björnar|Ej påbörjat|4:00| |
|    |Startvyn: Spara valda nall-kombinationer i Redux Store|Ej påbörjat |1:00| |
|    |Spelvyn: Göra det möjligt att flytta nallar, dvs en flyttad nalle ska tas bort från sin föregående plats|Ej påbörjat|2:30| |
|…|…|…|…|…|
|    |Summa| |14:30| |
|    |Tid sedan föregående iteration| | |95:30|
|    |Tid totalt i projektet| | |95:30|

### Micael Persson

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|2:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Administration|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Datastruktur: Hur ska björnarna representeras?|Ej påbörjat|2:00| |
|    |Testfall spelvyn|Ej påbörjat|4:00| |
|    |Referentgranskning|Ej påbörjat|3:00| |
|    |Skapa en gemensam soffa-komponent|Ej påbörjat|2:00| |
|…|…|…|…|…|
|    |Summa| |15:00| |
|    |Tid sedan föregående iteration| | |83:30|
|    |Tid totalt i projektet| | |83:30|

### Johnny Pesola

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|2:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Administration|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Datastruktur: Hur ska björnarna representeras?|Ej påbörjat|2:00| |
|    |Feedback från referentgranskning|Ej påbörjat|2:00| |
|    |Skapa en gemensam soffa-komponent|Ej påbörjat|2:00| |
|    |Spelvyn: Permutationer ska sparas i Redux Store|Ej påbörjat|6:00| |
|    |Ikoner|Ej påbörjat|4:00| | (Prioritera tasken ovan, Johnny!)
|…|…|…|…|…|
|    |Summa| |20:00| |
|    |Tid sedan föregående iteration| | |81:30|
|    |Tid totalt i projektet| | |81:30|

### Carolina Skov Pedersen
|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|2:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Kundmöte|Ej påbörjat|0:30| |
|    |Administration|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Bakgrundsbild|Ej påbörjat|1:00| |
|    |Ikoner|Ej påbörjat|5:00| |
|    |Nallegrafik|Ej påbörjat|7:00| |
|    |Resultatvyn: Research|Ej påbörjat|4:00| |
|    |Resultatvyn: CSS inline|Ej påbörjat|4:00| |
|…|…|…|…|…|
|    |Summa| |25:30| |
|    |Tid sedan föregående iteration| | |49:00|
|    |Tid totalt i projektet| | |49:00|

### Daniel Vedin

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|2:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Administration|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Datastruktur: Hur ska björnarna representeras?|Ej påbörjat|2:00| |
|    |Startvyn: Spara valda nall-kombinationer i Redux Store|Ej påbörjat|1:00| |
|    |Planera användartestning|Ej påbörjat|3:00| |
|    |Startvyn: Bara en colorpicker ska kunna vara öppen på samma gång|Ej påbörjat|4:00|
|    |Startvyn: Stäng colorpicker när man klickar utanför rutan|Ej påbörjat|4:00| |
|    |Testrapport 2|Ej påbörjat|0:30| |
|    |Foundation|Ej påbörjat|1:00| |
|…|…|…|…|…|
|    |Summa| |19:30| |
|    |Tid sedan föregående iteration| | |71:45|
|    |Tid totalt i projektet| | |71:45|

### Marco Villegas Tello

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Avslutat|3:00| |
|    |Handledarmöte|Avslutat|0:30| |
|    |Administration|Ej påbörjat|0:30| |
|    |Referentgranskning|Ej påbörjat|3:00| |
|    |Testfall|Ej påbörjat|3:00| |
|    |Resultatvyn: CSS inline|Ej påbörjat|1:00| |
|    |Redux research|Ej påbörjat|4:00| |
|…|…|…|…|…|
|    |Summa| |15:00| |
|    |Tid sedan föregående iteration| | |90:00|
|    |Tid totalt i projektet| | |90:00|

### Lisa Westlund

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|3:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Administration|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Soffor|Påbörjat|2:00| |
|    |Sparade permutationsvyn: Hämta sparade permutationer från Redux Store och rendera ut dynamiskt|Ej påbörjat|3:00| |
|    |Skapa en gemensam soffa-komponent|Ej påbörjat|1:00| |
|…|…|…|…|…|
|    |Summa| |11:00| |
|    |Tid sedan föregående iteration| | |99:00|
|    |Tid totalt i projektet| | |99:00|

## Risker som ska hanteras under iterationen

  - Testa applikationen på en fysisk iPad
  - Uppskatta att den funktionalitet vi ska implementera faktiskt kommer hinnas med under construction-fasen