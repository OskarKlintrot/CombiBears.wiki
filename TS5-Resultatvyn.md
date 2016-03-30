# TS5: Resultatvyn

## Testmiljöer
* iPad
* iOS9

## Testfall:


### TF:1 Resultatvyn visas
**Krav**: 1, U9

**Förkrav**: Användaren har en ipad

**Indata**: Användaren trycker på resultatvyn-knappen 

**Utdata**: Användaren ser resultatvyn

**Beskrivning**

1. Användaren spelar en omgång 
1. Användaren klickar på visa resultat
1. Applikationen visar antal möjliga permutationer och en tabell med alla hittade permutationer i form av nallar i soffor, de permutationer som inte hittats visas som halvtransparenta soffor i tabellen.  Applikationen visar också 2 knappar: "ny soffa" och "fortsätt spelomgång". 

### TF:2 Rendera ut en numerisk lista
**Krav**: 1, U9

**Förkrav**: Användaren har en ipad

**Indata**: Användaren trycker på resultatvyn-knappen  

**Utdata**: En numerisk lista renderas ut i resultatvyn

**Beskrivning**

1. 	Användaren spelar en omgång 
1. 	Användaren klickar på visa resultat
1. 	Applikationen renderar ut en numerisk lista med hittade och resterande permutationer 


### TF:3 Rendera ut hittade permutationer dynamiskt
**Krav**: 1, U9

**Förkrav**: Användaren har en ipad

**Indata**: Användaren trycker på visa resultat-knappen  

**Utdata**: Applikationen renderar ut hittade permutationer dynamiskt

**Beskrivning**  

1. 	Användaren klickar på visa resultat  
1. 	Applikationen renderar ut en lista med antal möjliga permutationer och en tabell med alla lösningar i form av nallar i soffor. 

### TF:4 Knappar
**Krav**: 1, U9

**Förkrav**: Användaren har en ipad

**Indata**: Användaren trycker på resultatvyn-knappen  

**Utdata**: Knappar renderas ut

**Beskrivning**

1. 	Användaren klickar på visa resultat
1. 	Applikationen visar 3 knappar, ny soffa, alla permutationer och fortsätt spelomgång

### TF:5 Rendera ut alla permutationer dynamiskt 
### (OBS. Denna funktionalitet är borttagen from. Leverans 5, 2016-03-07)
**Krav**: 1, U9

**Förkrav**: Användaren har en ipad

**Indata**: Användaren är i resultatvyn och trycker på knappen som visar alla lösningar

**Utdata**: Applikationen renderar ut alla permutationer dynamiskt

**Beskrivning**: 

1. 	Användaren klickar på visa lösningar
1. 	Applikationen renderar ut alla permutationer och en tabell med alla lösningar i form av nallar i soffor

### TF:6 Nytt spel-knappen
**Krav**: 1, U4

**Förkrav**: Användaren har en ipad

**Indata**: Användaren är i resultatvyn och trycker på nytt spel-knappen 

**Utdata**: Applikationen visar startvyn

**Beskrivning**

1. 	Användaren klickar på nytt spel-knappen
1. 	Applikationen tar oss till startvyn 

### TF:7 Tillbaka till spelomgången 
**Krav**: 1, U9

**Förkrav**: Användaren har en ipad

**Indata**: Användaren är i resultatvyn och trycker på tillbaka-knappen 

**Utdata**: Applikationen visar spelomgången man var i 

**Beskrivning**
 
1. 	Användaren klickar på tillbaka-knappen
1. 	Applikationen tar oss till spelomgången man var i  

