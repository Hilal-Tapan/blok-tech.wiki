# Component
### Wat is een progressive enhancement?


### Het idee
De progressive enhancement die ik heb toegepast in mijn app is een pop-up melding geven zodra iemand een review verstuurd. Eerst wou ik een carousel maken, echter is dit niet gelukt. Ik heb wel wat onderzoek erover en waarom het niet is gelukt. 

Voor de carousel dacht ik als browse API aan een aan drag and drop of aan de Intersection observer.

### Drag and drop
HTML Drag and Drop-interfaces stellen applicaties in staat om drag-and-drop-functies in browsers te gebruiken.
De gebruiker kan versleepbare elementen met een muis selecteren, die elementen naar een verplaatsbaar element slepen en ze neerzetten door de muisknop los te laten. Een doorschijnende weergave van de versleepbare elementen volgt de aanwijzer tijdens het slepen.

### Intersection observer
Deze kan worden ingezet om te zien welke elementen in een scrollend document in de viewport verschijnt. Vooral bij 'oneindig scrollende' pagina's is de Intersection Observer API onmisbaar omdat deze de prestaties van de pagina aanzienlijk verbetert. De Intersection Observer API registreert wanneer een element binnenkomt of is.

### Swipe carousel
Na lang met de carousel geknoeid te hebben lukte dit helaas niet met de drag and drop of intersection observer. Ik vond het lastig om het toe te passen omdat de images/hotspots uit de database werden ingeladen en bij alle voorbeelden en tutorials online was dat niet het geval. Ik werd er erg gefrustreerd van en was er heel lang mee bezig dus ik heb dat gelaten bij een carousel waar je doorheen kan scrollen. Dit word ook als een progressive enhancement beschouwd.

### Pop-up melding
Ook heb ik een andere progressive enhancement uitgewerkt en dat is dat je een pop-up bericht krijgt zodra je review is verzonden. Dit vond ik ook best lastig omdat Javascript niet mijn beste vak is. Uiteindelijk na veel knoeien was het toch gelukt en dit is de javascript code die ik daarvoor heb opgezet:

![Schermafbeelding 2022-04-10 om 22 07 45](https://user-images.githubusercontent.com/94321859/162637757-ca3385a5-aac6-4112-81a1-842a2d448fc6.png)

Als Javascript uit staat doet de knop het nog steeds en kan je nog steeds submitten alleen krijg je gewoon geen pop-up melding erover.

* https://blanken5.home.xs4all.nl/intersectionObserver.html
* Intersection Observer API - Web APIs | MDN. (2022, 9 februari). MDN. Geraadpleegd op 15 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API
* HTML Drag and Drop API - Web APIs | MDN. (2022, 14 maart). MDN. Geraadpleegd op 15 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API