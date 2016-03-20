## Guide - Bygga applikationen med Cordova
Det här är en guide som sammanfattar hur vi byggt projektet med Cordova för att
kunna skapa en iPhone app. Notera att Cordova-projektet innehåller bara det mest grundläggande för att vi skulle kunna testa så koden är kompatibel och inte mycket mer än det. Om appen ska publiceras bör
det ses över av en med mer erfarenhet först.

### Förkrav
För att kunna följa guiden behövs:

- NPM <https://www.npmjs.com/>
- Cordova <https://cordova.apache.org/>

### Bygg webbapplikationen med Webpack

1. Navigera till projektets root mapp.
2. Installera projektets beroenden med `npm install` (om allt inte installeras så kör även `npm install --dev`).
3. Bygg en statisk version av projektet med `npm run build`.
4. Navigera till mappen som heter `build`, dessa filer behövs i nästa steg.

### Bygg iOS-app med Cordova
1. Navigera till mappen `cordova` från projektets root.
2. Skapa en mapp som heter `www` eller töm den på filer om den redan existerar.
3. Kopiera filerna som skapades i mappen `build` i första delen och kopiera dem till `www` i cordova-projektet.
4. Kör kommandot `cordova prepare`.
5. Kör kommandot `cordova build`.
6. Navigera sedan till mappen `platforms/ios` där finns en fil som heter `CombiBears.xcodeproj`, öppna den i Xcode.
7. Kör applikationen i emulatorn eller direkt mot en inkopplad iOS-enhet.
