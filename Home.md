---
# Week van 11 oktober

### SVG's

**De voordelen van SVG's**  
SVG heeft verschillende problemen opgelost. We beginnen met de schaalbaarheid. Een van de grootste problemen die SVG oploste is de mogelijkheid om afbeeldingen en grafische elementen te schalen zonder verlies van kwaliteit. Traditionele bitmapafbeeldingen (zoals JPEG of PNG) verliezen hun scherpte wanneer ze vergroot worden, omdat ze bestaan uit een vaste set pixels. SVG gebruikt daarentegen wiskundige formules om vormen te maken, waardoor afbeeldingen scherp blijven, ongeacht hun grootte. [MDN Web Docs - Metadata in SVG](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/metadata)

Ten tweede kunnen SVG's meer metadata bevatten zoals beschrijvingen, titels, en copyrightinformatie via het <metadata> en <title> element. Dit verbetert toegankelijkheid door screen readers en draagt bij aan betere SEO, omdat zoekmachines de tekst in SVG-bestanden kunnen indexeren. Deze metadata biedt ook context voor auteursrechten en hergebruik van de afbeelding. [MDN Web Docs - Metadata in SVG](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/metadata)


# Information Design Tech Track

In deze wiki documenteer ik mijn technisch onderzoek, waarbij ik mijn keuzes verdedig, alternatieven bespreek en mijn voortgang en uitdagingen tijdens de ontwikkeling van mijn applicatie uitgebreid beschrijf.

## Concept

### Interesse voor mijn concept

#### Muziek
Muziek is al van jongs af aan een grote passie van me, wat niet vreemd is aangezien ik opgegroeid ben in een muzikaal gezin. Zelf ben ik DJ en draai ik regelmatig op de leukste feestjes. Veel inspiratie haal ik dan ook van Spotify. Elk jaar kijk ik uit naar mijn Spotify Wrapped, en op een gegeven moment vroeg ik me af of ik iets met al die data kon doen. Zo ontdekte ik de Spotify API, waarmee ik allerlei gegevens uit je account kan halen en op een visuele manier kan presenteren.

#### Vluchten
Vliegen is voor mij iets wat ik regelmatig doe, aangezien mijn moeder senior purser is. Het was altijd een avontuur om samen met haar op verschillende plekken te komen. Door die ervaring ben ik geïnteresseerd geraakt in alles rondom vliegvelden en luchtvaart. Onlangs ontdekte ik de Schiphol API, waarmee je allerlei informatie over vluchten kunt ophalen. Het leek me een interessante uitdaging om met deze data te werken en deze visueel weer te geven.

## Onderzoeksvraag

**“Hoe dansbaar en energiek zijn de nummers waar ik naar luister en hoe liggen deze in verband tot elkaar over een bepaalde periode?”**

## Database

Ik gebruik de Spotify API om een koppeling te maken met iemands luisteractiviteiten. Deze database is dynamisch en in real-time up-to-date met iemands Spotify account. De database bevat veel gegevens met soms vrij grote arrays met objecten.

Er is ontzettend veel op te halen uit iemand zijn account. De informatie die ik nodig heb zijn:

- Top Track
- Aanbevelingen
- Recent afgespeelde tracks
- Account (naam)

Per nummer haal ik de volgende gegevens op: 
- Naam
- Artiest
- Spotify-url
- Preview-url
- Cover afbeelding
- Duur
- Dansbaarheid
- Energie-niveau
- Populariteit

### Voorbeeld van de gegevens

```json
{
  "tracks": [
    {
      "album": {
        "name": "string",
        "release_date": "1981-12",
        "images": [
          {
            "url": "https://i.scdn.co/image/ab67616d00001e02ff9ca10b55ce82ae553c8228"
          }
        ],
        "uri": "spotify:album:2up3OPMp9Tb4dAKM2erWXQ"
      },
      "artists": [
        {
          "name": "string",
          "uri": "string"
        }
      ],
      "name": "string",
      "duration_ms": 0,
      "popularity": 0,
      "preview_url": "string",
      "uri": "string"
    }
  ]
}
```

# Workflow en Eindopdracht Spotify API Integratie

## Workflow

1. Vraag toegangssleutel
2. Laat gebruiker inloggen
3. Fetch bepaalde data
4. Filter bepaalde data
5. Laad data in visualisatie

## Eindopdracht

### Spotify API Verbinding en Inloggen

Het eerste wat ik doe, is verbinding maken met de Spotify API en de gebruiker de mogelijkheid geven om in te loggen en uit te loggen. Bij het laden van de pagina controleer ik eerst of er al een toegangstoken is opgeslagen in de sessie. Als dat het geval is, haal ik gebruikersinformatie op van de Spotify API. Als er geen token is, laat ik de gebruiker inloggen via de Spotify-autorisatiepagina.

Wanneer de gebruiker is ingelogd, kan ik de benodigde data gaan fetchen. Dit gebeurt met de onderstaande functie:

```javascript
const fetchUserData = async () => {
  try {
    const response = await fetch("https://api.spotify.com/v1/me", {
      headers: {
        Authorization: `Bearer ${accessToken}`,
      },
    });

    if (!response.ok) {
      if (response.status === 401) {
        logout(); // Logout wanneer token ongeldig is
      }
      throw new Error("API-fout");
    }

    const data = await response.json();
    userData = data;
    isLoggedIn = true;
  } catch (error) {
    console.error("Fout bij ophalen van gegevens:", error);
  } finally {
    isLoading = false;
  }
};
```

# Spotify API Integratie en Visualisatie

In dit project worden de gegevens van de Spotify API gebruikt om interactieve visualisaties te maken. De visualisatie is afhankelijk van vier belangrijke factoren:

1. **Type Chart** (Bubbel of Lijn)
2. **Type Nummers** (Top of Recent)
3. **Aantal Nummers** (10, 20, 30, 40 of 50)
4. **Tijdsperiode** (Kort, Medium of Lang)

## Type Chart

De **Type Chart** bepaalt hoe de visualisatie eruit zal zien:

- **Bubblechart**: Nummers worden weergegeven als "bubbels" die rondvliegen in een soort universum. Deze optie geeft een speelse uitstraling met interactieve effecten.
- **Linechart**: Deze optie biedt meer inzicht in de dansbaarheid en het energie-niveau van de nummers, wat vooral handig is om trends te visualiseren.

## Andere Selecties

De andere drie opties passen de fetch aan:

- **Type Nummers**: Dit bepaalt of je de **Toptracks** of de meest **Recent afgespeelde** nummers haalt.
- **Aantal Nummers**: Dit is het aantal nummers dat je wilt ophalen (bijvoorbeeld 10, 20, 30, 40 of 50).
- **Tijdsperiode**: Dit bepaalt de periode waarover je de topnummers haalt (Kort, Medium of Lang). 

Met deze keuzes kan de gebruiker bijvoorbeeld zijn 10 topnummers van het afgelopen jaar ophalen, of de 50 meest recent afgespeelde nummers bekijken. Dit maakt de visualisatie dynamisch, afhankelijk van de invoer van de gebruiker. De data is bovendien persoonsgebonden en wordt in real-time opgehaald.

## Standaardwaarden voor Selecties

```javascript
// Standaardwaarden voor de selecties
let chartType = 'BubbleChart'; // Universum of Inzicht
let trackType = 'top'; // Toptracks of Recent afgespeeld
let trackLimit = '20'; // Aantal nummers
let trackTerm = 'long_term'; // Tijdspanne van de toptracks
```

## Data Fetchen

Afhankelijk van de selectie van de gebruiker, worden de juiste API-endpoints aangesproken om de gegevens op te halen. Het fetchen van de gegevens gebeurt via een dynamisch endpoint, waarbij de URL wordt aangepast op basis van de geselecteerde opties. Er zijn twee hoofdcategorieën: **Toptracks** en **Recente Tracks**. 

### Toptracks

Voor **Toptracks** gebruiken we een endpoint dat de gegevens van de meest populaire tracks van de gebruiker ophaalt, gebaseerd op de geselecteerde tijdsperiode (kort, medium, lang). Dit wordt gedaan door het `trackTerm` parameter toe te voegen aan de URL. De beschikbare tijdsperioden voor de **Toptracks** zijn als volgt:

- `short_term`: de afgelopen 4 weken
- `medium_term`: de afgelopen 6 maanden
- `long_term`: alle tijd, maximaal 4 jaar

Bijvoorbeeld:

```javascript
const endpoints = {
  top: `https://api.spotify.com/v1/me/top/tracks?limit=${trackLimit}&time_range=${trackTerm}`,
};
```

## Recente Tracks

Zoals eerder genoemd, worden voor **Recente Tracks** de laatst afgespeelde nummers opgehaald. Dit gebeurt door het aanspreken van het endpoint voor recente tracks via de Spotify API. Het belangrijkste verschil is dat voor recente tracks geen tijdsperiode nodig is, in tegenstelling tot de **Toptracks**.

```javascript
const endpoints = {
  recent: `https://api.spotify.com/v1/me/player/recently-played?limit=${trackLimit}`,
};
```

## Data Ophalen

Na het bepalen welk type nummers we willen ophalen (Toptracks of Recente Tracks), moeten we de juiste API-endpoints aanroepen om de gegevens te verzamelen. Hieronder wordt uitgelegd hoe je de data ophaalt op basis van de gebruikersinstellingen.

### Ophalen van Toptracks

De gegevens voor **Toptracks** worden opgehaald via het endpoint voor de topnummers van de gebruiker, waarbij rekening wordt gehouden met de geselecteerde `trackTerm` (kort, medium, lang) en `trackLimit` (aantal nummers). Hier is hoe je dit kunt doen:

```javascript
// Ophalen van Toptracks
async function fetchTopTracks() {
  try {
    const response = await fetch(endpoints.top, {
      headers: {
        'Authorization': `Bearer ${accessToken}`, // Voeg het access token toe aan de headers
      },
    });

    // Controleer of de response succesvol was
    if (!response.ok) {
      throw new Error('Er is een fout opgetreden bij het ophalen van top tracks');
    }

    const data = await response.json();
    return data.items; // Haal de tracks uit de response
  } catch (error) {
    console.error('Fout bij het ophalen van top tracks:', error);
  }
}
```

## Ophalen van Recente Tracks

Zoals we eerder hebben besproken, worden **Recente Tracks** opgehaald via een ander endpoint, omdat dit geen tijdsperiode (`trackTerm`) vereist. Hier is de bijbehorende code om de laatst afgespeelde nummers op te halen:

```javascript
// Ophalen van Recente Tracks
async function fetchRecentTracks() {
  try {
    const response = await fetch(endpoints.recent, {
      headers: {
        'Authorization': `Bearer ${accessToken}`, // Voeg het access token toe aan de headers
      },
    });

    // Controleer of de response succesvol was
    if (!response.ok) {
      throw new Error('Er is een fout opgetreden bij het ophalen van recente tracks');
    }

    const data = await response.json();
    return data.items; // Haal de tracks uit de response
  } catch (error) {
    console.error('Fout bij het ophalen van recente tracks:', error);
  }
}
```

