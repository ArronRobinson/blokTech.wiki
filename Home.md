Mijn project voor Blok-Tech is een website waarmee gebruikers kunnen inloggen of een account kunnen aanmaken. Deze gebruikers kunnen film titels bekijken en deze toevoegen aan een watchlist. Ook kunnen ze zelf gekeken films toevoegen en deze een rating geven.


# Front-end Development

## Onderzoek PE

Progressive Enhancement is een benadering van webontwikkeling waarbij de nadruk ligt op het bouwen van een solide basisfunctionaliteit en vervolgens het toevoegen van verbeteringen om een betere ervaring te bieden aan gebruikers met geavanceerdere browsers of apparaten. Hier zijn een paar voorbeelden van Progressive Enhancement-technieken:

### Basis HTML-structuur: 
Begin met het creëren van een goed gestructureerd HTML-document dat begrijpelijk en bruikbaar is voor alle gebruikers, ongeacht hun apparaat of browsermogelijkheden. Dit omvat het gebruik van semantische HTML-tags en het bieden van betekenisvolle inhoud.

### CSS voor lay-out en stijl: 
Pas CSS toe om de presentatie en lay-out van de HTML-inhoud te verbeteren. Gebruik CSS om de visuele weergave te controleren, zoals kleuren, typografie en positionering. Dit zorgt ervoor dat zelfs gebruikers met minimale CSS-ondersteuning nog steeds toegang hebben tot de inhoud.

### Responsive webdesign: 
Implementeer responsive design technieken om de website aan te passen aan verschillende schermformaten en apparaten. Dit omvat het gebruik van mediaqueries, vloeibare grids en flexibele afbeeldingen om een naadloze ervaring te creëren op desktops, tablets en mobiele apparaten.

### Degradatie van JavaScript: 
Ontwikkel de website zodanig dat deze ook functioneel blijft zonder JavaScript. Zorg ervoor dat essentiële functionaliteiten zonder problemen werken, zelfs als JavaScript niet beschikbaar is of uitgeschakeld is in de browser van de gebruiker. Vervolgens kunnen geavanceerdere functionaliteiten worden toegevoegd voor gebruikers met JavaScript-ondersteuning.

### Afbeeldingsoptimalisatie: 
Optimaliseer afbeeldingen voor snelle laadtijden en een betere gebruikerservaring. Maak gebruik van technieken zoals compressie, lazy loading en het leveren van verschillende formaten op basis van het apparaat van de gebruiker.

## Onderzoek API's

### RapidAPI - moviedatabase

De RapidAPI MovieDatabase API is een RESTful API die ontwikkelaars in staat stelt om informatie op te halen uit een uitgebreide filmdatabase. Deze API biedt toegang tot gegevens zoals filminformatie, cast en crew, trailers, recensies, beoordelingen en meer. Het bevat een enorme collectie films, van klassiekers tot de nieuwste releases, en biedt gedetailleerde informatie over elke film, waaronder titel, releasedatum, plot, genres, budget, opbrengst, duur en taal.

### Belangrijkste kenmerken en functionaliteiten:

Zoeken naar films: Met de API kunnen ontwikkelaars zoeken naar films op basis van titels, trefwoorden, acteurs, regisseurs en meer. Dit stelt gebruikers in staat om specifieke films op te zoeken en de bijbehorende informatie op te halen.

Filminformatie: De API biedt gedetailleerde informatie over elke film, zoals de plot, releasedatum, duur, taal, budget, opbrengst, productiemaatschappij en nog veel meer. Hierdoor kunnen ontwikkelaars uitgebreide filmweergaven maken en deze informatie in hun applicaties gebruiken.

Cast en crew: Naast filminformatie biedt de API ook toegang tot gegevens over de cast en crew van elke film. Ontwikkelaars kunnen informatie opvragen over de acteurs, regisseurs, schrijvers en andere betrokkenen bij de filmproductie.

Trailers en beeldmateriaal: De API stelt ontwikkelaars in staat om trailers, posters en andere beeldmateriaal van films op te halen. Dit maakt het mogelijk om visuele elementen van films te integreren in applicaties en websites.

Beoordelingen en recensies: Gebruikers kunnen beoordelingen en recensies van films opvragen via de API. Dit biedt mogelijkheden voor het weergeven van gebruikersbeoordelingen en het genereren van filmaanbevelingen op basis van beoordelingen.

```
const apiKey = "YOUR_API_KEY";
const movieTitle = "Interstellar";

fetch(`https://moviesdatabase.p.rapidapi.com/movie/${encodeURIComponent(movieTitle)}`, {
  method: "GET",
  headers: {
    "X-RapidAPI-Key": apiKey,
    "X-RapidAPI-Host": "moviesdatabase.p.rapidapi.com",
    "Content-Type": "application/json"
  }
})
  .then(response => response.json())
  .then(data =>

```

### TMDB - movie database

De TMDB Movie Database API is een RESTful API die ontwikkelaars in staat stelt om filmgerelateerde informatie op te halen uit de TMDB-database. Deze database bevat een enorme collectie films, inclusief details zoals titel, releasedatum, plot, cast, crew, beoordelingen, posters, trailers en meer. Met behulp van de API kunnen ontwikkelaars de gegevens in hun applicaties gebruiken en interactieve ervaringen rondom films creëren.

### Belangrijkste kenmerken en functionaliteiten:

Filminformatie: De API biedt uitgebreide informatie over films, waaronder titel, plot, releasedatum, duur, genres, productiemaatschappijen, talen en meer. Ontwikkelaars kunnen deze informatie gebruiken om gedetailleerde filmweergaven te maken en gebruikers inzicht te geven in de inhoud van films.

Zoeken naar films: Ontwikkelaars kunnen de API gebruiken om films te zoeken op basis van titels, trefwoorden, genres en andere criteria. Dit maakt het mogelijk om specifieke films op te zoeken en de bijbehorende details op te halen.

Cast en crew: De API biedt informatie over de cast en crew van films, inclusief acteurs, regisseurs, schrijvers en andere betrokkenen. Dit stelt ontwikkelaars in staat om informatie over betrokken personen weer te geven en gerelateerde films te ontdekken.

Beoordelingen en recensies: Gebruikers kunnen beoordelingen en recensies van films opvragen via de API. Dit biedt mogelijkheden om gebruikersbeoordelingen weer te geven en de waardering van films te presenteren.

Trailers en beeldmateriaal: De API biedt toegang tot trailers, posters en ander beeldmateriaal van films. Ontwikkelaars kunnen deze media integreren in hun applicaties om een visuele ervaring rondom films te creëren.

Hier is een voorbeeld van hoe de TMDB Movie Database API kan worden gebruikt om filminformatie op te halen:

```
const apiKey = "YOUR_API_KEY";
const movieTitle = "Interstellar";

fetch(`https://api.themoviedb.org/3/search/movie?api_key=${apiKey}&query=${encodeURIComponent(movieTitle)}`)
  .then(response => response.json())
  .then(data => {
    if (data.results.length > 0) {
      const movie = data.results[0];
      console.log("Titel: " + movie.title);
      console.log("Releasedatum: " + movie.release_date);
      console.log("Plot: " + movie.overview);
      //

```

### Codepen - Movie poster API

Een Movie Poster API is een RESTful API die ontwikkelaars in staat stelt om filmposters op te halen en te integreren in hun applicaties of websites. Deze API's bevatten een uitgebreide verzameling posters van films, variërend van klassiekers tot de nieuwste releases. De API biedt ontwikkelaars een gemakkelijke en gestandaardiseerde manier om filmposters op te halen en te gebruiken in hun eigen projecten.

### Belangrijkste kenmerken en functionaliteiten:

Zoeken naar posters: De Movie Poster API stelt ontwikkelaars in staat om te zoeken naar specifieke filmposters op basis van verschillende criteria, zoals titel, acteurs, genre, releasedatum, en meer. Dit maakt het mogelijk om gericht specifieke posters op te halen die relevant zijn voor het gewenste project.

Diverse formaten en kwaliteit: Een Movie Poster API biedt meestal verschillende formaten en kwaliteitsopties voor de filmposters. Ontwikkelaars kunnen kiezen uit verschillende resoluties, waaronder hoge resolutie (HD) of lage resolutie, afhankelijk van de behoeften van hun applicatie of website.

Integratie in applicaties: Ontwikkelaars kunnen de Movie Poster API integreren in hun applicaties of websites door het gebruik van API-calls. Deze API-calls stellen ontwikkelaars in staat om de gewenste filmposters op te halen en deze dynamisch weer te geven in hun gebruikersinterface.

Automatische updates: Een goede Movie Poster API wordt regelmatig bijgewerkt met nieuwe filmposters, zodat ontwikkelaars altijd toegang hebben tot de nieuwste en meest relevante beeldmateriaal voor hun projecten. Dit zorgt ervoor dat de API altijd up-to-date blijft met de nieuwste releases en trends in de filmindustrie.

Hier is een voorbeeld van hoe een Movie Poster API kan worden gebruikt om filmposters op te halen:

```
const apiKey = "YOUR_API_KEY";
const movieTitle = "Interstellar";

fetch(`https://api.movieposterapi.com/posters?api_key=${apiKey}&title=${encodeURIComponent(movieTitle)}`)
  .then(response => response.json())
  .then(data => {
    if (data.length > 0) {
      const poster = data[0].image_url;
      console.log("Filmposter: " + poster);
      // Voeg de poster toe aan de gewenste locatie in de applicatie of website
    }
  });

```


Uiteindelijk heb ik besloten om de Codepen - Movie poster API te gebruiken, omdat de eerste API niet werkte en de tweede API geld kostte.
De Movie poster API was erg gemakkelijk te implementeren in mijn code al moest ik wel wat aanpassingen maken. Ik heb namelijk niet gebruik gemaakt van de zoekbalk functie die wel gebruikt was in Codepen. 

### Mijn code:

```
fetch("https://api.themoviedb.org/3/discover/movie?api_key=15d2ea6d0dc1d476efbca3eba2b9bbfb")
  .then(response => response.json())
  .then(data => {
    console.log(data.results[0].title);
    data.results.forEach(title => {
      // Create an image element
      var img = document.createElement("img");

      // Set the source attribute to the movie poster URL
      img.src = "http://image.tmdb.org/t/p/w500/" + title.poster_path;

      // Add the "img-responsive" class for styling (optional)
      img.classList.add("img-responsive");

      // Append the image element to the desired container on your page
      document.getElementById("poster-container").appendChild(img);

      console.log(title.title);
    });
  })
  .catch(error => {
    console.log(error);
  }); 

```


