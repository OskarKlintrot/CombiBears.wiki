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
#### A: Välja björn (upprepa tills önskat antal björnar finns)
1. Användaren trycker på en björn.
2. Applikationen visar en färgpalettruta, där redan valda färger inte går att välja igen.
3. Användaren väljer en färg.
4. Applikationen stänger rutan och färglägger den valda björnen.

#### B: Välja soffa (upprepa tills soffan som önskas syns)
1. Användaren trycker på en pil under eller över soffan som visas.
2. Applikationen visar en ny soffa.

#### C: Starta
1. Användaren trycker på startknappen.
2. Applikationen startar ett nytt spel med de valda speldetaljerna samt räknar ut antal kombinationer av dessa.

### Alternativa aktiviteter
#### A(a): Användaren väljer inte björnar
1. Applikationen använder två förvalda björnar.

#### A3(a): Användaren stänger ner färgpalettrutan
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
#### A: Placera en björn (upprepa tills alla björnar är där användaren vill ha dem)
1. Användaren plockar upp en björn och sätter den på en ny plats.
2. Applikationen registrerar legal plats i närheten och sätter björnen där.

#### B: Ta bort alla björnar ur soffan
1. Användaren trycker på "börja om" knappen.
2. Applikationen flyttar alla björnar som sitter på soffan till sina platser på golvet.

#### C: Spara kombination
1. Användaren trycker på knappen "Spara kombination".
2. Applikationen lägger till kombinationen i listan av sparade kombinationer och placerar alla björnar på golvet.

### Alternativa aktiviteter

#### A2(a): Det finns ingen legal plats i närheten
1. Applikationen placerar björnen på en ledig plats på golvet.

#### C1(a): Alla nallar är inte utplacerade
1. Användaren kan inte klicka på knappen, vilket visas grafiskt.

#### C2(a): Kombinationen är redan sparad
1. Applikationen visar för användaren att applikationen redan är sparad.

### Huvudflöde
* Aktivitet A
* Aktivitet C

### Alternativa flöden
#### 1: Användaren ångrar sig efter att ha placerat björnar i soffan och tar bort dem
* Aktivitet A
* Aktivitet B
* Huvudflöde

#### 2: Användaren försöker spara en kombination som redan finns
* Huvudflöde
* (Aktivitet B)
* Huvudflöde

## AF 3: Spela omgång

### Användare
Elever i åldersgruppen 6-9 år.

### Beskrivning av användningsfall
Användaren spelar en omgång.

### Startvillkor
Användaren har tryckt på "starta" knappen i startvyn.

### Slutvillkor
Användaren skickas till resultatvyn.

### Alternativt Slutvillkor
Användaren skickas till startvyn.

### Aktiviteter
#### A: Spara en kombination (upprepa som längst tills det inte finns några kombinationer kvar)
1. Användarfall 2

#### B: Spelet är slut
1. Applikationen meddelar användaren om att spelet är slut.
2. Användaren trycker bort meddelande.
3. Applikationen skickar användaren till resultatvyn.

#### C: Se lösning
1. Användaren navigerar till resultatvyn och trycker på knappen "se lösning".
2. Applikationen visar alla möjliga kombinationer, där de kombinationer som användaren inte hittat är speciellt markerade.

#### D: Avsluta spelet
1. Användaren trycker på "ny soffa" knappen.
2. Applikationen skickar användaren till startvyn.

### Huvudflöde
* Aktivitet A
* Aktivitet B

### Alternativa flöden
#### 1: Användaren tittar på facit innan spelet är slut
* Aktivitet A
* Aktivitet C
* Aktivitet B

#### 2: Användaren avslutar pågående spel
* (Aktivitet A)
* Aktivitet D

## AF 4: Visa resultat

### Användare
Elever i åldersgruppen 6-9 år.

### Beskrivning av användningsfall
Användaren väljer att visa resultat, för att se om samtliga kombinationer hittats eller ej. Användaren har möjlighet att visa lösningen för ej hittade kombinationer.

### Startvillkor
Användaren spelar en omgång.

### Slutvillkor
Användaren ser resultatet.

### Aktiviteter
#### A: Visa resultat
1. Användaren klickar på "Visa resultat"
2. Applikationen beräknar resultatet och visar dels en mätare bestående av antal möjliga kombinationer och antal hittade kombinationer, dels en lista av samtliga hittade kombinationer i form av nallar i soffor. De kombinationer som eventuellt inte hittats visas i form av platshållare sist i listan.

#### B: Visa lösning
1. Användaren klickar på "Visa lösning".
2. Applikationen visar de ej hittade kombinationerna genom att byta ut platshållarbilderna till kombinationer som visar lösningarna.

### Huvudflöde
* Aktivitet A
* (Aktivitet B)
