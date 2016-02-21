## Analyser av föregående iteration

### Projektledare
Alla började koda på vyerna genom att använda våra wireframes som mall tillsammans med basgrafiken för att göra statiska vyer i React. Vi har även gjort klart referentgranskningen och tagit hand om den feedback vi fick.

### Tekniskt ansvariga
Pixi spelvyn anpassades och mergades med master, dock krävdes redigering i bilioteket react-pixi som inte har stöd för all funktionalitet som finns i Pixi. Det här kommer vara ett återkommande problem och är en eventuell tidsfälla. En utmaning att få till ett drop event i react-pixi biblioteket då det inte verkar finnas stöd för det. Vi kikar på react-dnd med react-dnd-touch-backend. Kanske inte är drag-and-drop i det mest visuellt tilltalande sättet, men klart genomförbart.

### Kund-/kravansvariga
Vi hade kundmöte måndag 8 februari och fick svar på de frågor vi hade om grafik och vilka möjligheter som ska finnas i spelet (till exempel om man ska kunna fortsätta en spelomgång efter att man har fått se alla möjliga kombinationer). Vi har inte haft någon mer kontakt med kunden under veckan utöver kundmötet.

### Testansvariga
Den här iterationen skrev vi vår första testrapport. Den innehåller inte direkt mycket, men det gör ju inte applikationen heller just nu så det går nog jämnt ut till slut. Skulle vilja påminna alla att inte glömma av att skriva testfall (och testspecifikationer om det behövs) så att det går att testa applikationen i slutet av varje iteration. Den här gången var det bara två 'grupper' som skrivit.

## Mål med kommande iteration
 - Dokumentera mjukvaruarkitekturen
 - Börja implementera Redux för interaktivitet
 - Ta fram gemensamma React-komponenter
 - Skriva CSS för layouten av applikationen
 - Ta fram en grund för den riktiga grafiken, till exempel nallar och soffor

## Tidsrapportering

### Ingela Bladh    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte|Avslutat|2:00|1:15|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Kundmöte |Avslutat|1:00|0:30|
|    |Daily Scrum|Avslutat|1:00|0:45|
|    |Referentgranskning|Avslutat|1:00|0:45|
|    |Uppdatering av risklista efter feedback från referentgruppen|Avslutat|0:30|1:30|
|    |Vyn sparade kombinationer|Avslutat|9:00|11:15|
|    |Testfall för sparade kombinationer-vy|Avslutat|1:00|1:00|
|    |Användarfall (alternativa scenarion)|Avslutat|2:00|1:15|
|…|…|…|…|…|
|    |Summa| |18:00|18:45|
|    |Tid sedan föregående iteration| | |42:00|
|    |Tid totalt i projektet| | |60:45|

### Oskar Klintrot    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte|Avslutat|3:00|3:00|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Daily Scrum|Avslutat|1:00|0:45|
|    |Referentgranskning|Avslutat|4:00|3:00|
|    |Feedback från referentgruppen|Avslutat|2:00|2:00|
|    |Merge to master|Avslutat|1:00|2:15|
|    |Startvy - info|Avslutat|3:00|1:30|
|    |Startvy - soffa|Avslutat|5:00|4:15|
|    |Startvy - container|Avslutat|0:00|2:15|
|    |Problem med Git|Avslutat|0:00|0:30|
|    |Spela in Redux-demo|Avslutat|0:00|2:00|
|…|…|…|…|…|
|    |Summa| |19:30|22:00|
|    |Tid sedan föregående iteration| | |50:00|
|    |Tid totalt i projektet| | |72:00|

### Micael Persson    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte 4|Avslutat|2:00|1:15|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Daily Scrum|Avslutat|1:00|1:00|
|    |Referentgranskning|Avslutat|1:00|0:30|
|    |Feedback från referentgruppen|Avslutat|0:30|0:00|
|    |Spelvy|Pågående|16:00|13:00|
|    |Vyn för sparade kombinationer|Avslutat|0:00|0:30|
|    |Administration|Avslutat|0:30|0:30|
|…|…|…|…|…|
|    |Summa| |21:30|17:15|
|    |Tid sedan föregående iteration| | |42:15|
|    |Tid totalt i projektet| | |59:30|

### Johnny Pesola    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte|Avslutat|2:00|1:15|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Daily Scrum|Avslutat|1:00|0:30|
|    |Spelvy pixi|Pågående|12:00|13:30|
|    |Merge med master|Avslutat|3:00|4:15|
|    |Läs på om redux|Pågående|1:00|2:15|
|    |Läs på om react-dnd|Pågående|0:00|1:30|
|    |Feedback från referentgruppen|Avslutat|0:30|0:15|
|    |Referentgranskning|Avslutat|1:00|0:15|
|…|…|…|…|…|
|    |Summa| |21:00|24:15|
|    |Tid sedan föregående iteration| | |31:45|
|    |Tid totalt i projektet| | |56:00|

### Carolina Skov Pedersen    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte 1|Avslutat|2:00|2:00|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Kundmöte|Avslutat|1:00|0:30|
|    |Daily Scrum|Avslutat|1:00|0:30|
|    |React Research|Pågående|8:00|6:15|
|    |Resultats vy|Pågående|3:00|1:30|
|    |Bakgrundsbild|Pågående|3:00|2:00|
|    |Referensgranskning|Pågående|1:00|0:30|
|    |Feedback från referentgruppen|Pågående|0:30|0:00|
|…|…|…|…|…|
|    |Summa| |20:00|13:45|
|    |Tid sedan föregående iteration| | |31:15|
|    |Tid totalt i projektet| | |45:00|

### Daniel Vedin    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte 1|Avslutat|2:00|2:00|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Referensgranskning|Pågående|1:00|0:45|
|    |Feedback från referentgruppen|Avslutat|0:30|0:15|
|    |Daily Scrum|Avslutat|1:00|1:00|
|    |Testrapport|Avslutat|1:30|1:00|
|    |Testfall|Avslutat|2:00|2:30|
|    |Startvy: Nallar|Avslutat|4:00|6:00|
|    |Startvy: Options|Avslutat|3:00|3:15|
|    |Startvy: ColorPicker|Pågående|4:00|6:00|
|…|…|…|…|…|
|    |Summa| |19:30|23:15|
|    |Tid sedan föregående iteration| | |23:15|
|    |Tid totalt i projektet| | |46:30|

### Marco Villegas Tello    

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte 1|Avslutat|2:00|2:00|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Resultatvy/React Research|Påbörjat|16:00|22:00|
|    |Referensgranskning|Avslutat|0:30|0:30|
|    |Referentgruppens Feedback |Avslutat|0:30|0:30|
|…|…|…|…|…|
|    |Summa| |19:30|25:30|
|    |Tid sedan föregående iteration| | |43:30|
|    |Tid totalt i projektet| | |69:00|

### Lisa Westlund   

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------:|
|    |Iterationsplaneringsmöte|Avslutat|3:00|2:15|
|    |Handledarmöte|Avslutat|0:30|0:30|
|    |Daily scrum|Avslutat|1:00|0:45|
|    |Referentgranskning|Avslutat|4:00|4:00|
|    |Feedback från referentgruppen|Avslutat|2:00|1:00|
|    |Basgrafik|Avslutat|1:00|1:00|
|    |Vyn för sparade kombinationer|Avslutat|6:00|11:15|
|    |Testfall för sparade kombinationer|Avslutat|1:00|1:00|
|…|…|…|…|…|
|    |Summa| |18:30|21:45|
|    |Tid sedan föregående iteration| | |48:15|
|    |Tid totalt i projektet| | |70:00|

### Burn down chart

![Burn down chart](pics/BurnDownCharts/3.png)

## Iterationsplanering

### Ingela Bladh

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|3:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Kolla över layouten, använd Foundation vid behov|Ej påbörjat|1:30| |
|    |Inline CSS|Ej påbörjat|2:00| |
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00| |
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00| |
|    |Kundmöte|Ej påbörjat|0:30| |
|    |Presentation Elaboration|Ej påbörjat|4:00| |
|    |Kravlista|Ej påbörjat|2:30| |
|    |Permutationer/kombinatorik|Ej påbörjat|1:00| |
|…|…|…|…|…|
|    |Summa| |19:00| |
|    |Tid sedan föregående iteration| | |60:45|
|    |Tid totalt i projektet| | |60:45|

### Oskar Klintrot

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|4:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|0:30| |
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00| |
|    |Permutationer/kombinatorik|Ej påbörjat|3:00| |
|    |Välja soffa - antal sitsar i startvyn|Ej påbörjat|3:00| |
|    |Arkitektur - Design Diagram|Ej påbörjat|2:00| |
|    |Merge to Master|Ej påbörjat|1:00| |
|    |Gemensamma komponenter|Ej påbörjat|2:00| |
|…|…|…|…|…|
|    |Summa| |18:00| |
|    |Tid sedan föregående iteration| | |72:00|
|    |Tid totalt i projektet| | |72:00|

### Micael Persson

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|3:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00| |
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00| |
|    |Implementera React drag'n'drop i en ny spelvy|Ej påbörjat|12:30| |
|    |Administration|Ej påbörjat|0:30| |
|…|…|…|…|…|
|    |Summa| |20:30| |
|    |Tid sedan föregående iteration| | |59:30|
|    |Tid totalt i projektet| | |59:30|

### Johnny Pesola

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|3:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00| |
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00| |
|    |Implementera React drag'n'drop i en ny spelvy|Ej påbörjat|12:30| |
|…|…|…|…|…|
|    |Summa| |20:00| |
|    |Tid sedan föregående iteration| | |56:00|
|    |Tid totalt i projektet| | |56:00|

### Carolina Skov Pedersen
|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Kolla över layouten, använd Foundation vid behov|Ej påbörjat|1:30| |
|    |Inline CSS|Ej påbörjat|2:00| |
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00| |
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00| |
|    |Bakgrundsbild|Ej påbörjat|3:00| |
|    |Statisk resultatvy|Ej påbörjat|6:00| |
|    |Grundnalle - Objektgrafik i Illustrator|Ej påbörjat|4:00| |
|…|…|…|…|…|
|    |Summa| |20:30| |
|    |Tid sedan föregående iteration| | |45:00|
|    |Tid totalt i projektet| | |45:00|

### Daniel Vedin

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|3:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Kolla över layouten, använd Foundation vid behov|Ej påbörjat|1:30| |
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00| |
|    |Revidera testmallen|Ej påbörjat|0:30| |
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00| |
|    |Revidera användarfallen - Användare/System|Ej påbörjat|4:00| |
|    |Statisk startvy|Ej påbörjat|4:00| |
|    |Presentation Elaboration|Ej påbörjat|4:00| |
|…|…|…|…|…|
|    |Summa| |21:30| |
|    |Tid sedan föregående iteration| | |46:30|
|    |Tid totalt i projektet| | |46:30|

### Marco Villegas Tello

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|3:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Kolla över layouten, använd Foundation vid behov|Ej påbörjat|1:30| |
|    |Inline CSS|Ej påbörjat|2:00| |
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00| |
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00| |
|    |Statisk resultatvy - Visa lösningar|Ej påbörjat|4:00| |
|    |Statisk resultatvy - Dolda lösningar|Ej påbörjat|5:00| |
|…|…|…|…|…|
|    |Summa| |20:00| |
|    |Tid sedan föregående iteration| | |69:00|
|    |Tid totalt i projektet| | |69:00|

### Lisa Westlund

|Krav|Uppgift|Status|Skattad tid (h:mm)|Verklig tid (h:mm)|
|----|-------|------|--------------:|--------------------:|
|    |Iterationsplaneringsmöte|Ej påbörjat|4:00| |
|    |Handledarmöte|Ej påbörjat|0:30| |
|    |Daily Scrum|Ej påbörjat|1:00| |
|    |Kolla över layouten, använd Foundation vid behov|Ej påbörjat|1:30| |
|    |Inline CSS|Ej påbörjat|2:00| |
|    |Refaktorera alla komponenter till Stateless Functions|Ej påbörjat|2:00| |
|    |Revidera testfall - Användare/System|Ej påbörjat|1:00| |
|    |Revidera användarfallen - Användare/System|Ej påbörjat|4:00| |
|    |Revidera risklistan, gå över sannolikhet/konsekvens|Ej påbörjat|0:30| |
|    |Soffor - Objektgrafik i Illustrator|Ej påbörjat|3:30| |
|…|…|…|…|…|
|    |Summa| |20:00| |
|    |Tid sedan föregående iteration| | |70:00|
|    |Tid totalt i projektet| | |70:00|

## Risker som ska hanteras under iterationen
 - Lös drag'n'drop-funktionalitet
 - Implementera interaktivitet med hjälp av Redux
