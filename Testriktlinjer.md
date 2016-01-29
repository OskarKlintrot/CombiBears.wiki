# Testriktlinjer
## Introduktion
Detta dokument beskriver riktlinjer för hantering och genomförande av tester. Syftet med dokumentet är att ge en översikt över hur tester är avsedda att användas samt saker man bör tänka på när man genomför tester.
## Syfte
Syftet med tester i vårt projekt är att hitta, identifiera och motverka fel i vårt system. Testarbetet består av ett antal aktiviteter som genomlöper samtliga delar av systemutvecklingen. Testernas mål är inte att försöka hitta 100 % av alla fel som kan uppstå i olika sammanhang, då detta inte är möjligt. Testerna vi gör kan aldrig bevisa att vårt system är felfritt, därför så skrivs testerna med fokus på systemets krav och mål. På så sätt kan testerna visa att applikationen fungerar enligt dess syfte.
## Testmiljö
Varje test ska helst utföras i samma miljö och operativsystem som slutanvändaren kommer använda; i vårt fall så är maskinen en Ipad och operativsystemet iOS9. Vilken testmiljö som har används kommer specificeras i varje testrapport.
## Felhantering
Om fel hittas vid test är det mycket viktigt att utreda vad som är orsaken till felet. Detta kan till exempel vara felaktiga test förutsättningar, fel i applikationen, fel i funktionanrop eller tillämpnings fel.
Om det förväntade resultatet avviker, skrivs det i testrapporten. Felet beskrivs så exakt som möjligt genom specifikation av vad som gick fel och vad som gjordes när felet inträffade.
## Förslagshantering
Om testaren har förslag på hur systemet kan förbättras kan detta skrivas som en kommentar i testrapporten. Förslagen tas sedan upp av hela gruppen på nästkommande iterationsmöte. Ett extra möte kan även utföras om förslaget är av sådan art att ett beslut måste tas snabbt. 
## Testfall
Testfall skrivs av hela projektgruppen vid behov men ansvaras för av de testansvariga. Testfallen testar systemets krav på en teknisk nivå och kan med fördel utgå från användarfallen. Testfall skrivs enligt testfallsmallen. Målet med ett skrivet testfall är att en utomstående person till projektet enkelt ska kunna genomföra testet. Varje testfall anges en testfalls kod, till exempel: “TF:1”
Varje testfall läggs i en testspecifikation. Ett testfall kan enbart tillhöra en testspecifikation.
## Testfallsmall
#### Testfallskod: Testfalls Titel
Krav1(, Krav2, Krav3)

Ev. förkrav eller speciell konfiguration av testmiljön.

Indata specifikation, d.v.s. vilken indata skall användas

Utdata specifikation, d.v.s. vilken utdata förväntas

Steg för steg beskrivning hur testfallet genomförs, optimalt är att kunna referera till ett användarfall:

* Steg 1
* Steg 2
    * Steg 2.1
        * Steg 2.1.1
* ...

Ev. kontroll av efterkrav, t.ex. hur man kontrollerar att databasen är uppdaterad.
## Testspecifikation
Testspecifikationen innehåller en samling med testfall. Utöver det så innehåller testspecifikationen även information om vilka utvecklingsmiljöer testfallen kan testas i. Testspecifikationer innehåller inte eventuella enhetstester, utan fokuserar enbart på testfall. Enhetstester är varje enskild projektmedlems ensak och är inte obligatoriskt Varje testspecifikation anges en beskrivande kod, till exempel “TS:1”
Varje testspecifikation ges ett beskrivande namn av vad testfallen handlar om. Testfallen i en testspecifikation behöver nödvändigtvis inte handla om samma krav, men de skall vara relaterade till varandra på något sätt.
## Testspecifikationsmall
**Testspecifikationskod:** TS: X

**Titel:**

**Testmiljöer:**

### Testfall:
*lista med testfall, se testfalls mall*
## Testrapport
Testrapporten visar all information som behövs för att beskriva hur ett test gått till. Den beskriver vilken testspecifikation som har testats, vilken del av systemet som har testats, vilken testansvarig som har testat, vilken version av systemet som har testats och resultatet av testerna. Fel som uppstått under testerna skrivs som issues i github och fördelas sedan på iterationsmötet. Testrapporten innehåller inte tester som inte kunnat testas på grund av att koden för testet inte skrivits än. Det är viktigt påföljande testrapporter även testar äldre testrapporters tester. Att testerna fungerat i en testrapport är inte en garanti till att de fungerar i nästa.
## Testrapportmall
**Datum:** YYYY-MM-DD

**Version av system:**

**Testspecifikationer:** TS:X, (TS.X)

**Testmiljö:**

**Testare:**

### TestspecifikationsKod: Testspecifikations Titel
#### TestfallsKod: Testfalls Titel
**Status:** Pass/Fail

**Kommentar:** Anges bara om kommentaren anses bidra med någonting.

***

## Testanalys
Kommentarer angående helhets känslan av systemet. Hur känns systemet? Finns det något att förbättra? Hittades fel utöver det som testats?

