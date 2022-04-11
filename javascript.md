# Wat is een API?
"Een API (Application Programming Interface) is een software-interface die het mogelijk maakt dat twee applicaties met elkaar kunnen communiceren. Je zou kunnen zeggen de boodschapper die een verzoek indient bij een provider en vervolgens het antwoord terugkoppelt.
API’s zorgen voor alle interacties tussen applicaties, gegevens en apparaten. Ze maken de overdracht van gegevens van systeem naar systeem mogelijk. API’s bieden een gestandaardiseerde toegang tot alle applicatiegegevens of apparaten; of het nu gaat om toegang tot cloudapplicaties zoals Salesforce of om het shoppen vanaf je mobiel"(Schoemaker,2019).


## Mijn Third party API
Ik wou als third party API google recensies inladen, na lang zoeken kwam ik erachter dat deze allemaal geld kostte. Dus ging ik opzoek naar een gratis review API. Deze vond ik bij [fakerest API](https://fakerestapi.com) waar ze neppe reviews hadden van bedrijven zoals Apple, Adobe, Amazon etc. 

![Schermafbeelding 2022-04-11 om 16 38 28](https://user-images.githubusercontent.com/94321859/162763626-4c919835-7134-4167-87d7-557e0377f37e.png)

![Schermafbeelding 2022-04-11 om 16 38 20](https://user-images.githubusercontent.com/94321859/162763649-cb0780d5-fa7f-4caa-92d5-f33166bb0445.png)


Na overleg met Danny vond hij dat ik hiermee gewoon aan de slag kon gaan, omdat de techniek belangrijker was dan dat het neppe reviews waren. Dus ging ik aan de slag. Ik was hier in totaal 4 dagen mee bezig want ik vond het behoorlijk lastig. Zo lastig dat ik het bijna had opgegeven en ermee wou stoppen. Uiteindelijk had ik toch wat student assistentes bericht en kreeg van Deanne een [Codepen](https://codepen.io/deannabosschert/pen/ExWKvxv?editors=1010 ) die me wat verderop hielp. Na een opzetje geschreven te hebben liep ik weer vast en vroeg aan Melvin of die er met mij samen naar kon kijken omdat verder alle studentassistentes niet beschikbaar waren. Melvins uitleg was super super fijn!! Hij legde me uit wat ik fout deed en hierna lukte het me en deed de API het met deze code:

[Api link](https://www.fakerestapi.com/datasets/api/v1/mnc-companies-reviews.json)

![Schermafbeelding 2022-04-10 om 22 07 29](https://user-images.githubusercontent.com/94321859/162637766-5d71f182-0a97-4e68-b670-138114b36460.png)


![Schermafbeelding 2022-04-10 om 23 26 48](https://user-images.githubusercontent.com/94321859/162640558-0e4d3fa1-c461-4800-9702-21861351a39a.png)


## Op het web

![Schermafbeelding 2022-04-10 om 23 10 12](https://user-images.githubusercontent.com/94321859/162640529-badec376-6517-4d0a-9d9f-ce7c83b4bdc6.png)

Zo ziet de API eruit in mijn app. Het zijn dus neppe reviews van grote bedrijven. Ik kon kiezen welke informatie ik allemaal wou laten zien maar ik heb gekozen voor reviewed_by en de review zelf. Dit heb ik gekozen omdat de gebruiker in mijn app ook deze punten kan invullen, zo sluit dit aan op elkaar.

**Bronnen:**
* https://www.salesforce.com/nl/blog/2019/10/wat-is-een-api.html
* https://fakerestapi.com  
* https://codepen.io/deannabosschert/pen/ExWKvxv?editors=1010
