Load functies draaien tijdens de server side rendering en laat je data ophalen voordat de pagina gerenderd is.
Dit voorkomt lange spinners en laat direct de pagina aan de gebruiker zien.

Voorbeeld:
export async function load() {
  const name = 'SvelteKit';
  return { name };
}

<h1>Welkom bij {data.name}!</h1>

sveltekit voert 'load()' uit voordat de pagina rendert
die functie geeft { name: 'SvelteKit' } terug
die data komt automatisch in het component

Normaal word de data pas opgehaald als de pagina gerenderd is en kan je dus een spinner zien. Met load() laat de pagina opeens in en zie je alle data.
