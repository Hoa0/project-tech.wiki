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
