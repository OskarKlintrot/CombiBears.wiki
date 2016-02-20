# Användningsfall

## AF 1: Starta en spelomgång

### Aktörer
Elever i åldersgruppen 6-9 år.

### Beskrivning av användningsfall
Aktören ska ha möjlighet att starta en spelomgång.

### Startvillkor
Aktören har startat applikationen.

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
