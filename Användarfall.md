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
2. Applikationen startar ett nytt spel med de valda speldetaljerna samt räknar ut antal permutationer av dessa.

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

## AF 2: Spara permutation

### Användare
Elever i åldersgruppen 6-9 år.

### Beskrivning av användningsfall
Användaren placerar björnar i soffan och sparar permutationen.

### Startvillkor
Användaren spelar en omgång.

### Slutvillkor
permutationen är sparad och visas i listan med sparade permutationer.

### Aktiviteter
#### A: Placera en björn (upprepa tills alla björnar är där användaren vill ha dem)
1. Användaren plockar upp en björn och sätter den på en ny plats.
2. Applikationen registrerar legal plats i närheten och sätter björnen där.

#### B: Ta bort alla björnar ur soffan
1. Användaren trycker på "börja om" knappen.
2. Applikationen flyttar alla björnar som sitter på soffan till sina platser på golvet.

#### C: Spara permutation
1. Användaren trycker på knappen "Spara permutation".
2. Applikationen lägger till permutationen i listan av sparade permutationer och placerar alla björnar på golvet.

### Alternativa aktiviteter

#### A2(a): Det finns ingen legal plats i närheten
1. Applikationen placerar björnen på en tom platshållare till vänster på skärmen.

#### C1(a): Alla nallar är inte utplacerade
1. Användaren kan inte klicka på spara-knappen, vilket visas grafiskt genom att inte vara klickbar.

#### C2(a): permutationen är redan sparad
1. Applikationen visar grafiskt för användaren att applikationen redan är sparad.

### Huvudflöde
* Aktivitet A
* Aktivitet C

### Alternativa flöden
#### 1: Användaren ångrar sig efter att ha placerat björnar i soffan och tar bort dem
* Aktivitet A
* Aktivitet B
* Huvudflöde

#### 2: Användaren försöker spara en permutation som redan finns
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

### Aktiviteter
#### A: Spara en permutation (upprepa som längst tills det inte finns några permutationer kvar)
1. Användarfall 2

#### B: Spelet är slut
1. Applikationen skickar användaren till resultatvyn, där två kungakronor markerar att alla permutationer hittats.

#### C: Se resultat
1. Användaren navigerar till resultatvyn.
2. Applikationen visar alla kvarvarande möjliga permutationer som halvtransparenta, medan de permutationer som användaren redan hittat visas i full färg.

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
Användaren väljer att visa resultat, för att se om samtliga permutationer hittats eller ej, samt få möjlighet att se lösningen för ej ännu hittade permutationer.

### Startvillkor
Användaren spelar en omgång.

### Slutvillkor
Användaren ser resultatet.

### Aktiviteter
#### A: Visa resultat
1. Användaren klickar på "Visa resultat"
2. Applikationen beräknar resultatet och visar dels en mätare bestående av antal möjliga permutationer och antal hittade permutationer , dels en lista av samtliga hittade permutationer i form av nallar i soffor. De permutationer som eventuellt inte hittats visas som halvtransparenta.

### Huvudflöde
* Aktivitet A