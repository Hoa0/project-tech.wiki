# Closures
Binnen in JavaScript heb je een feature “closure”, waarbij een intern functie toegang heeft tot de variabelen van de buitenste functie. 

Closures heeft drie soorten scope skeletten:
* Het heeft toegang tot zijn eigen scope – variabelen zijn gedefinieerd tussen de accolades `{ }`
* Heeft toegang to de variabele van de buitenste functie. 
* Heeft toegang to de globale variabelen.

**Voorbeeld 1: closure** <br>
In dit voorbeeld zijn twee functie weergegeven.
* `function outer()` is het buitenste functie, die een variabele `var b = 10;` heeft en de `function inner()` teruggeeft.

* `function inner ()` heeft een variabelen `var a = 20;` Deze functie heeft toegang tot de variabelen `b` die in functie outer staat.

```JavaScript
function outer() {
   var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```