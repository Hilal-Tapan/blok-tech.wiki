# Component
### Wat is een progressive enhancement?
"Progressieve verbetering is een ontwerpfilosofie die een basislijn van essentiële inhoud en functionaliteit biedt aan zoveel mogelijk gebruikers, terwijl de best mogelijke ervaring alleen wordt geleverd aan gebruikers van de modernste browsers die alle vereiste code kunnen uitvoeren.

Het woord progressief in progressieve verbetering betekent het creëren van een ontwerp dat een eenvoudigere maar nog steeds bruikbare ervaring biedt voor gebruikers van oudere browsers en apparaten met beperkte mogelijkheden, terwijl het tegelijkertijd een ontwerp is dat de gebruikerservaring verbetert naar een meer boeiende, volledig uitgeruste ervaring voor gebruikers van nieuwere browsers en apparaten met uitgebreidere mogelijkheden"(MDN contributors,2022).


### Het idee
De progressive enhancement die ik heb toegepast in mijn app is een pop-up melding geven zodra iemand een review verstuurd. Ook heb ik een carousel waar je doorheen kan scrollen en de data hierbinnen wordt ingeladen vanuit de database.

Voor de carousel dacht ik als browse API aan een aan drag and drop of aan de Intersection observer. Dus er volgt wat onderzoek daarover:

### Drag and drop
HTML Drag and Drop-interfaces stellen applicaties in staat om drag-and-drop-functies in browsers te gebruiken.
De gebruiker kan versleepbare elementen met een muis selecteren, die elementen naar een verplaatsbaar element slepen en ze neerzetten door de muisknop los te laten. Een doorschijnende weergave van de versleepbare elementen volgt de aanwijzer tijdens het slepen.

### Intersection observer
Deze kan worden ingezet om te zien welke elementen in een scrollend document in de viewport verschijnt. Vooral bij 'oneindig scrollende' pagina's is de Intersection Observer API onmisbaar omdat deze de prestaties van de pagina aanzienlijk verbetert. De Intersection Observer API registreert wanneer een element binnenkomt of is.

### Swipe carousel
Na lang met de carousel geknoeid te hebben lukte dit helaas niet met de drag and drop of intersection observer. Ik vond het lastig om het toe te passen omdat de images/hotspots uit de database werden ingeladen en bij alle voorbeelden en tutorials online was dat niet het geval. Ik werd er erg gefrustreerd van en was er heel lang mee bezig dus ik heb dat gelaten bij een carousel waar je doorheen kan scrollen. De hotspots worden uit de database geladen, dit word ook als een progressive enhancement beschouwd.

![Schermafbeelding 2022-04-10 om 23 05 53](https://user-images.githubusercontent.com/94321859/162639835-03a144c3-6397-4543-91e8-6c3b7a24720e.png)

![Schermafbeelding 2022-04-10 om 23 07 35](https://user-images.githubusercontent.com/94321859/162639899-4b3897dc-390a-4f74-b6bb-98fd9e92f48f.png)


### Pop-up melding
Ook heb ik een andere progressive enhancement uitgewerkt en dat is dat je een pop-up bericht krijgt zodra je review is verzonden. Dit vond ik ook best lastig omdat Javascript niet mijn beste vak is. Uiteindelijk na veel knoeien was het toch gelukt en dit is de javascript code die ik daarvoor heb opgezet:

![Schermafbeelding 2022-04-10 om 22 07 45](https://user-images.githubusercontent.com/94321859/162637757-ca3385a5-aac6-4112-81a1-842a2d448fc6.png)

![Schermafbeelding 2022-04-10 om 23 10 12](https://user-images.githubusercontent.com/94321859/162640014-9cf129ce-3d88-4e4a-93ce-3b44d99c0936.png)

Als Javascript uit staat doet de knop het nog steeds en kan je nog steeds submitten alleen krijg je gewoon geen pop-up melding erover.

* https://blanken5.home.xs4all.nl/intersectionObserver.html
* Intersection Observer API - Web APIs | MDN. (2022, 9 februari). MDN. Geraadpleegd op 15 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API
* HTML Drag and Drop API - Web APIs | MDN. (2022, 14 maart). MDN. Geraadpleegd op 15 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API
* https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement