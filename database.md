# Database
De database die we gebruiken is MongoDb en dan met name Atlas en Compass. MongoDb atlas is een gratis database waar je database in een cloud online opslaat. Je importeert en verstuurd deze data via Compass die je download op je computer.
Het installeren van MongoDb vond ik in het begin was lastig, maar dit kwam omdat ik een verkeerde video keek. Vervolgens werd ik verwezen naar het juiste linkje door Danny en met dit linkje was het zeker te doen. 

Verder had ik wel moeite met de database koppelen aan mijn server, maar de videos van Sonja waren erg fijn. Uiteindelijk is het goedgekomen maar ik was wel een hele dag bezig met de database installeren, koppelen etc. Nu die het doet vind ik hem erg fijn en heb twee mapjes binnen de database namelijk:
* Images
* Reviews

De images zijn de hotspot foto's. De reviews zijn de reviews die de gebruiker zelf invult in de app, deze worden in dit mapje opgeslagen.

![](https://github.com/Hilal-Tapan/blok-tech/blob/main/static/images/database.png)
![](https://github.com/Hilal-Tapan/blok-tech/blob/main/static/images/database%20service.png)


## Database cheatsheet
Cheatsheet backend

Req. = request
Res. = respond

.send = The .send() method on the res object forwards any data passed as an argument to the client-side. The method can take a string, array, and an object as an argument.

.status = The .status() method on the res object will set a HTTP status code of 404.

.redirect = The redirect() method on the res object will direct the client side to a different page. If a user inputs their login credentials on the client-side, the .redirect() method will facilitate the switch to their access page.

.render = The .render() method accepts an HTML file as an argument and sends it to the client-side. The method also accepts an optional second argument, a locals object, with custom properties to define the file sent to the client-side. Using the .render() method on the res object will send the HTML file shark.html and the local object with the status property to the client-side.

.end = The .end() method will terminate the response cycle. It is recommended to use the .end() method as the last call in your response to the client-side.


App.get = get request (opvragen)
App.post = post request (ergens posten)


CRUD=
* Create (of insert): Toevoegen van nieuwe gegevens.
* Read (of select): Opvragen van gegevens.
* Update: Wijzigen van gegevens.
* Delete: Verwijderen van gegevens.


Async = alle methoden die het await sleutelwoord gebruiken, moeten als async worden gemarkeerd

Await = "wacht op" een Task . Plaats dit trefwoord vóór de Task om asynchroon te wachten tot het klaar is

The async keyword turns a method into an async method, which allows you to use the await keyword in its body. When the await keyword is applied, it suspends the calling method and yields control back to its caller until the awaited task is complete. await can only be used inside an async method.


Params =
- if you have the route /student/:id, then the “id” property is available as req.params.id.
- params. An object containing parameter values parsed from the URL path. For example if you have the route /user/:name , then the "name" from the URL path wil be available as req.params.name .


Body parser:  body-parser extraheert het volledige body van een inkomende request en geeft het weer op req.body.


Query = Door middel van een query kan je opdrachten aan een database geven en data/informatie ophalen of aanpassen. Een query zorgt ervoor dat de data leesbaar is voor mensen, als je het ophaalt. Zonder queries zou je niet veel aan een database hebben.
Met queries kun je:
* Data/informatie toevoegen
* Data/informatie ophalen
* Data/informatie aanpassen
* Data/informatie verwijderen


Dirname = 
De __dirname in een knooppuntscript retourneert het pad van de map waar het huidige JavaScript-bestand zich bevindt.
Het is minder gevoelig voor fouten volgens stackoverflow.
