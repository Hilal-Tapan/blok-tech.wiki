# Templating
De progressive enhancement die ik heb toegepast in mijn app is een pop-up melding geven zodra iemand een review verstuurd. Eerst wou ik een carousel maken, echter is dit niet gelukt. Ik heb wel wat onderzoek erover en waarom het niet is gelukt. Als Third party API laat ik recensies in.

Voor de carousel dacht ik als browse API aan ik aan drag and drop of aan de Intersection observer.

### Drag and drop
HTML Drag and Drop-interfaces stellen applicaties in staat om drag-and-drop-functies in browsers te gebruiken.
De gebruiker kan versleepbare elementen met een muis selecteren, die elementen naar een verplaatsbaar element slepen en ze neerzetten door de muisknop los te laten. Een doorschijnende weergave van de versleepbare elementen volgt de aanwijzer tijdens het slepen.

### Intersection observer
Deze kan worden ingezet om te zien welke elementen in een scrollend document in de viewport verschijnt. Vooral bij 'oneindig scrollende' pagina's is de Intersection Observer API onmisbaar omdat deze de prestaties van de pagina aanzienlijk verbetert. De Intersection Observer API registreert wanneer een element binnenkomt of is.

### Progressive enhancement
Na lang met de carousel geknoeid te hebben lukte dit helaas niet. Ik vond het lastig om het toe te passen omdat de images/hotspots uit de database werden ingeladen en bij alle voorbeelden en tutorials online was dat niet het geval. Ik werd er erg gefrustreerd van en was er heel lang mee bezig dus ik heb dat gelaten bij een carousel waar je doorheen kan scrollen.

Echter heb ik wel een andere progressive enhancement uitgewerkt en dat is dat je een pop-up bericht krijgt zodra je review is verzonden. Dit vond ik ook best lastig omdat Javascript niet mijn beste vak is. Uiteindelijk na veel knoeien was het toch gelukt en dit is de javascript code die ik daarvoor heb opgezet:

![Schermafbeelding 2022-04-10 om 22 07 45](https://user-images.githubusercontent.com/94321859/162637757-ca3385a5-aac6-4112-81a1-842a2d448fc6.png)

Als Javascript uit staat doet de knop het nog steeds en kan je nog steeds submitten alleen krijg je gewoon geen pop-up melding erover.

### Third party API
Ik wou als third party API google recensies inladen, na lang zoeken kwam ik erachter dat deze allemaal geld kostte. Dus ging ik opzoek naar een gratis review API. Deze vond ik bij [fakerest API](https://fakerestapi.com) waar ze neppe reviews hadden van bedrijven zoals Apple, Adobe, Amazon etc. Na overleg met Danny vond hij dat ik hiermee gewoon aan de slag kon gaan, omdat de techniek belangrijker was dan dat het neppe reviews waren. Dus ging ik aan de slag. Ik was hier in totaal 4 dagen mee bezig want ik vond het behoorlijk lastig. Zo lastig dat ik het bijna had opgegeven en ermee wou stoppen. Uiteindelijk had ik toch wat student assistentes bericht en kreeg van Deanne een [Codepen](https://codepen.io/deannabosschert/pen/BaLwVEd?editors=0010 ) die me wat verderop hielp. Na een opzetje geschreven te hebben liep ik weer vast en vroeg aan Melvin of die er met mij samen naar kon kijken omdat verder alle studentassistentes niet beschikbaar waren. Melvins uitleg was super super fijn!! Hij legde me uit wat ik fout deed en hierna lukte het me en deed de API het met deze code:

[Api link](https://www.fakerestapi.com/datasets/api/v1/mnc-companies-reviews.json)

![Schermafbeelding 2022-04-10 om 22 07 29](https://user-images.githubusercontent.com/94321859/162637766-5d71f182-0a97-4e68-b670-138114b36460.png)


**Bronnen:**
* https://blanken5.home.xs4all.nl/intersectionObserver.html
* Intersection Observer API - Web APIs | MDN. (2022, 9 februari). MDN. Geraadpleegd op 15 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API
* HTML Drag and Drop API - Web APIs | MDN. (2022, 14 maart). MDN. Geraadpleegd op 15 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API
* https://fakerestapi.com  
* https://codepen.io/deannabosschert/pen/BaLwVEd?editors=0010 
