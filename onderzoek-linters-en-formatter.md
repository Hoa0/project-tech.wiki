# Linter & formatter
## Video linting
Linting with ESLint (https://www.youtube.com/watch?v=clzTwZgMlqE)
Voordat ik met linters aan de slag ging, heb ik eerst dit video bekeken en geprobeerd om de stappen te volgen. Helaas was dit geen succes bij mij, omdat de instructies niet overeenkwamen waardoor ik andere stappen heb ondernomen. Hierdoor kreeg ik de standaard configuratie en werkte de linter niet naar behoren. De tool gaf bijvoorbeeld geen foutmeldingen, terwijl ik expres een stukje foute code heb neergezet. Vervolgens heb ik alles verwijderd en ESLint via NPM gedownload en die stappen gevolgd. 


## ESLint
ESLint is een handige tool voor het detecteren van fouten in javascript code. Wanneer er tijdens het coderen problemen zijn ontdekt geeft het programma vervolgens mogelijke oplossingen ervoor. Bijvoorbeeld als je `;` (puntkomma) vergeet of een functie die niet goed is afgesloten, geeft het programma dit aan. ESLint biedt ook mogelijkheid waarbij je zelf de configuratie kan aanpassen, waarin je zelf kan aangeven welke regels je wilt gebruiken in je project.

## Stylelint
Is een moderne linter die helpt met het vermijden van fouten in je css, html etc. Ook met stylelint kan je de configuratie helemaal zelf bepalen. Deze linter heb ik vooral gebruikt voor mijn css bestanden goed te ordenen.

command line
``` Commandline
// naar mijn css bestand folder
npx stylelint static/css/style.css
```

Hieronder een voorbeeld van mijn output bij het toepassen van stylelint. Eventuele fouten worden weergegeven per regels in de terminal. 

**Stylelint configuratie**<br>
Hieronder de configuratie file van de stylelint die ik heb toegepast. Ik heb bijvoorbeeld bij regel 13 aangegeven dat ik maximaal maar 2 witregels mag hebben in mijn CSS-document. 

## Prettier
Prettier is een formatter voor js, html, css etc. Deze tool zorgt ervoor dat je code consistent blijven en verwijderd de style die niet van toepassing zijn. Ook voor deze tool is het mogelijk om je eigen configuratie te bepalen.
- tool wijzigt het hele project op consistenties voor opmaak 

## Bronnen

**Linters:**

ESLint (2021). Geraadpleegd van, https://www.npmjs.com/package/eslint <br>
The Coding Train (2018, 13 maart). Linting with ESLint. Geraadpleegd van, https://www.youtube.com/watch?v=clzTwZgMlqE <br>
Stylelint (2021). Geraadpleegd van, https://stylelint.io <br>
Stylelint (2021). Confguration. Geraadpleegd van, https://stylelint.io/user-guide/configure 

**Formatter:**

Prettier (2021). Geraadpleegd van, https://prettier.io/docs/en/install.html 
