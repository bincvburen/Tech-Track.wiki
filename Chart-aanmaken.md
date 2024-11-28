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
