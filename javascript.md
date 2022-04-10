# Templating
De progressive enhancement die ik zal toepassen op mijn app is het mooier uitwerken van mijn swipe carousel als browse API en als third party API wil ik google recensies inladen bij de hotspots.

Als browse API dacht ik aan drag and drop of Intersection observer.

### Drag and drop
HTML Drag and Drop-interfaces stellen applicaties in staat om drag-and-drop-functies in browsers te gebruiken.
De gebruiker kan versleepbare elementen met een muis selecteren, die elementen naar een verplaatsbaar element slepen en ze neerzetten door de muisknop los te laten. Een doorschijnende weergave van de versleepbare elementen volgt de aanwijzer tijdens het slepen.

### Intersection observer
Deze kan worden ingezet om te zien welke elementen in een scrollend document in de viewport verschijnt. Vooral bij 'oneindig scrollende' pagina's is de Intersection Observer API onmisbaar omdat deze de prestaties van de pagina aanzienlijk verbetert. De Intersection Observer API registreert wanneer een element binnenkomt of is.

### Progressive enhancement
Na lang hiermee geknoeid te hebben lukte dit helaas niet. Ik vond het lastig om het toe te passen omdat de images/hotspots uit de database werden ingeladen en bij alle voorbeelden en tutorials online was dat niet het geval. Ik werd er erg gefrustreerd van en was er heel lang mee bezig dus ik heb dat gelaten bij een carousel waar je doorheen kan scrollen.

Echter heb ik wel een andere progressive enhancement uitgewerkt en dat is dat je een pop-up bericht krijgt zodra je review is verzonden. Dit vond ik ook best lastig omdat Javascript niet mijn beste vak is. Uiteindelijk na veel knoeien was het toch gelukt en dit is de javascript code die ik daarvoor heb opgezet:

* ```const reviews = document.getElementsByClassName("reviewtje");```
* ```const reviewsLabel = document.querySelectorAll(".submit-review-label");```

* ```//Na het klikken verschijnt de pop-up, zodra iemand klikt op de knop word het zichtbaar met initial```
* ```document.getElementById("review-submit").addEventListener("click", () => {```
* ``` document.getElementById("submit-text").style.display = "initial";```
* ```});```


### Third party API
Ik wou als third party API google recensies inladen, na lang zoeken kwam ik erachter dat deze allemaal geld kostte. Dus ging ik opzoek naar een gratis review API, Deze vond ik bij [fakerest API](https://fakerestapi.com) waar ze neppe reviews hadden van bedrijven zoals Apple, Adobe, Amazon etc. Na overleg met Danny vond hij dat ik hiermee gewoon aan de slag kon, omdat de techniek belangrijker was dan dat het neppe reviews zijn. Dus ik ging aan de slag. Ik was hier in totaal 4 dagen mee bezig want ik vond het behoorlijk lastig. Uiteindelijk is het gelukt met deze code:

```fetch('https://www.fakerestapi.com/datasets/api/v1/mnc-companies-reviews.json')```
 ```.then(res => res.json())```
 ```.then(data => {```
  ```   // Slicen, ik wil er maar 3 zien.```
   ```  const threeReviews = data.data.slice(0, 3);```

    ``` // Loopen met forEach```
   ```  threeReviews.forEach(review => {```

    ```     const reviewHtml =```
     ```        `   
    ```         <h2 class="review-name">${review.reviewed_by}</h2>```
    ```         <p class="review-description">${review.review}</p>  ```
     ```        `
       ```  // Een container voor in de HTML aanmaken```
     ```    const reviewContainer = document.getElementById('apiReviews')```
     ```    reviewContainer.innerHTML += reviewHtml```
      ```});```
```    });```

Bron: https://blanken5.home.xs4all.nl/intersectionObserver.html
* Intersection Observer API - Web APIs | MDN. (2022, 9 februari). MDN. Geraadpleegd op 15 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API

* HTML Drag and Drop API - Web APIs | MDN. (2022, 14 maart). MDN. Geraadpleegd op 15 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API