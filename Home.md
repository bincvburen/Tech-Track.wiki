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
