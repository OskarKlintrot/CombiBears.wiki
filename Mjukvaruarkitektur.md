# Mjukvaruarkitektur

## Arkitekturellt signifikanta krav

### Applikationen ska fungera på iPad

Applikationen ska användas av lärare i för- och lågstadiet i Karlstad kommun och de har bara tillgång till iPad i sitt arbete, därför måste applikationen fungera på iPad.

#### Konsekvenser

Applikationen byggs som en webbapp som ska gå att bygga för iOS genom att använda **Cordova**. Kunden har tagit på sig att publicera den på App Store men vill att applikationen ska fungera som en webbapp tills den är publicerad. Eftersom appen ska användas på en enhet med enbart touch som input kommer **React drag'n'drop** att användas tillsammans med **React d'n'd touch backend** för att möjliggöra drag'n'drop på just enheter med touch.

### Applikationen ska fungera offline

Kunden vill att applikationen ska fungera offline.

#### Konsekvenser

Ingen back-end kommer användas. Applikationen byggs med **Webpack** till en enda boundle som går att köra enbart på klientsidan. För att webbappen ska fungera offline används både **ServiceWorkers** (implementeras genom biblioteket **UpUp**) och **AppCache**. AppCache används trots att det inte rekommenderas då det är enda sättat att få en webbapp att fungera offline på iOS.

### Utvecklingen av appen ska gå att tas över av andra utvecklare

Efter att kursen är slut ska andra utvecklare kunna ta över och fortsätta utveckla applikationen. Därför bör inte mindre kända ramverk och tekniker användas.

#### Konsekvenser

För att sköta versionshanteringen används **Git** och **GitHub** som är mycket välanvänt inom webbbranschen. För att få en enhetlig och konsekvent kod används **ESLint**. Som ramverk används **React**. Det är inte det vanligaste Javascript-ramverket men är välanvänt, populärt och lätt att lära sig.

### En stor mängd state ska hanteras

Eftersom ingen back-end ska användas och därmed inte heller någon databas för att lagra någon data på eftersom appen ska fungera offline måste alla data att hanteras på klienten.

#### Konsekvenser

**Redux** är mycket väl lämpat att användas tillsammans med React för att hantera staten på klienten.

### Applikationen ska fungera utan text

Eftersom inte alla användare kommer vara läskunniga måste applikationen gå att förstå utan att text används.

#### Konsekvenser

Inga tekniska konsekvenser men mycket arbete kommer behöva läggas på att ta fram ikoner och liknande som går att förstå utan att vara läskunnig.

## Tekniska specifikation

### Tekniker

 - React
   - Front-end ramverk
 - Redux
   - Hanterar staten
 - React drag'n'drop
   - Möjliggör d'n'd tillsammans för React
 - React d'n'd touch backend
   - Gör att d'n'd fungerar på enheter med touch
 - UpUp (ServiceWorkers)
   - Gör att applikationen fungerar offline i moderna webbläsare
 - AppCache
   - Gör att applikationen fungerar offline i omoderna webbläsare

## Verktyg

 - Cordova
   - Används för att bygga applikationen för iOS
 - Webpack
   - Används för att skapa en boundle så att applikationen kan programmeras i ES2015
 - Git
   - Används för versionshanteringen
 - GitHub
   - Hostar källkoden
 - ESLint
   - Lintar koden

## Design diagram

![UML Design Diagram](pics/UMLDesignDiagram.png)

## Mappstruktur
``` Bash
+---app
|   +---components
|   |   +---root
|   |   +---savedCombinationsView
|   |   +---shared
|   |   \---startView
|   +---redux
|   |   +---actions
|   |   \---store
|   |       \---reducers
|   \---scripts
|       \---upup
\---www
    \---public
        +---css
        \---pics
            +---bears
            +---icons
            \---sofas
```
