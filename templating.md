# Templating
Met een templating engine kun je statische templates gebruiken in je applicatie. Tijdens runtime vervangt de template engine de variabelen in een template bestand door werkelijke waarden en transformeert de template in een HTML-bestand dat naar de client wordt verzonden. Op deze manier wordt het makkelijk gemaakt om een HTML-pagina te ontwerpen. Je kan verschillende componenten invoegen met een templating engine zoals een navigatie header, zonder op elke HTML-pagina de hele code te zetten, maar door het aan te roepen. Op de foto hieronder heb ik een voorbeeld daarvan op regel 10.

![](https://github.com/Hilal-Tapan/blok-tech/blob/main/static/images/template%20engine.png)

Tijdens mijn onderzoek naar welke templating engine in wou gebruiken neigde ik heel erg naar Handlebars. Echter kwam ik erachter dat de installatie hiervan erg lastig was en niet heel veel tutorials beschikbaar waren. Toen heb ik besloten EJS te gebruiken. EJS was een stuk makkelijker om te downloaden en er waren onwijs veel tutorials beschikbaar. Dit hielp enorm en om het mezelf wat makkelijker te maken besloot ik EJS te gebruiken. 

"EJS: EJS of Embedded Javascript Templating is een template-engine die wordt gebruikt door Node.js. De templating engine helpt bij het maken van een HTML-sjabloon met minimale code. Het kan ook gegevens in de HTML-sjabloon aan de clientside injecteren en de uiteindelijke HTML produceren. EJS is een eenvoudige templating engine die wordt gebruikt om HTML-opmaak te genereren met gewoon JavaScript. Het helpt ook om JavaScript in HTML-pagina's in te sluiten" (GeeksforGeeks, 2021). 

voor de installatie heb ik deze code gebruikt in de terminal:
* ```npm install ejs --save```


* GeeksforGeeks. (2021, 10 juli). Use EJS as Template Engine in Node.js. Geraadpleegd op 15 maart 2022, van https://www.geeksforgeeks.org/use-ejs-as-template-engine-in-node-js/