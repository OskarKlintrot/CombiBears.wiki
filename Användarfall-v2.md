# Användningsfall

## AF 1: Starta en spelomgång

### Användare
Elever i åldersgruppen 6-9 år.

### Beskrivning av användningsfall
Användaren ska ha möjlighet att starta en spelomgång.

### Startvillkor
Användaren har startat applikationen. Startvyn visar tvåsitssoffan och två förvalda björnar.

#### Alternativt startvillkor
Användaren har avslutat en spelomgång och ska påbörja en ny. Startvyn visar senast använda inställningar.

### Slutvillkor
Spelvyn visas.

### Aktiviteter
#### A: Välja björn (Upprepa tills önskat antal björnar finns)
1. Användaren trycker på en björn.
2. Applikationen visare en färgpalett ruta, där alla redan valda färger inte går att välja igen.
3. Användaren väljer en färg.
4. Applikationen stänger rutan och färgar den valda björnen.

#### B: Välja soffa (Upprepa tills soffan som önskas syns)
1. Användaren trycker på en pil under eller över soffan som visas.
2. Applikationen visar en ny soffa.

#### C: Starta
1. Användaren trycker på start knappen.
2. Applikationen startar ett nytt spel med de valda speldetaljerna samt räknar ut antal kombinationer av dessa.

### Alternativa aktiviteter
#### A(a): Användaren väljer inte björnar
1. Applikationen använder två förvalda björnar.

#### A3(a): Användaren stänger ner färgpalett rutan
1. Applikationen färglägger inte björnen.

#### B(a): Användaren väljer inte soffa
1. Applikationen använder den förvalda soffan.

### Huvudflöde
* Aktivitet A
* Aktivitet B
* Aktivitet C

### Alternativa flöden
#### 1: Användaren väljer soffa före björnar
* Aktivitet B
* Aktivitet A
* Aktivitet C


## AF 2: Spara kombination

### Användare
Elever i åldersgruppen 6-9 år.

### Beskrivning av användningsfall
Användaren placerar björnar i soffan och sparar kombinationen.

### Startvillkor
Användaren spelar en omgång.

### Slutvillkor
Kombinationen är sparad och visas i listan med sparade kombinationer.

### Aktiviteter
#### A: Placera en björn (Upprepa tills alla björnar är där användaren vill ha dom)
1. Användaren plockar upp en björn och sätter den på en ny plats
2. Applikationen registrerar legal plats i närheten och sätter björnen där.

#### B: Ta bort alla björnar ur soffan
1. Användaren trycker på ‘börja om’ knappen
2. Applikationen flyttar alla björnar som sitter på soffan till sina platser på golvet

#### C: Spara kombination
1. Användaren trycker på knappen ‘Spara kombination’.
2. Applikationen lägger till kombinationen i listan av sparade kombinationer och placerar alla björnar på golvet.

### Alternativa aktiviteter

#### A2(a): Det finns ingen legalplats i närheten
1. Applikationen placerar björnen på en ledig plats på golvet

#### C1(a): Alla nallar är inte utplacerade
1. Användaren kan inte klicka på knappen, vilket visas grafiskt.

#### C2(a): Kombinationen är redan sparad
1. Applikationen visar för användaren att applikationen redan är sparad.

### Huvudflöde
* Aktivitet A
* Aktivitet C

### Alternativa flöden
#### 1: Användaren ångrar sig efter att ha placerat björnar i soffan och tar bort dom
* Aktivitet A
* Aktivitet B
* Huvudflöde

#### 2: Användaren försöker spara en kombination som redan finns
* Huvudflöde
* (Aktivitet B)
* Huvudflöde
