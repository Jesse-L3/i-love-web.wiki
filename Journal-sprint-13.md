# Mijn journal van het hele 2 de jaar

Hier houd ik dagelijks/ regelmatig bij wat ik per dag heb gedaan. 


## 4 september introductie SvelteKit

**Wat is SvelteKit en wat zijn frameworks**

Een framework is een set van tools, bibliotheken en regels die je helpen bij het bouwen van software. In de code wereld word het gebruikt om met een vaste code structuur te werken zodat alles sneller en makkelijker verloopt. In het algemeen zijn frameworks bedoeld om bepaalde taken en problemen eenvoudiger te maken zodat een programmeur beter kan focussen op unieke aspecten van zijn/haar project

Svelte Kit is zelf ook een framework. SvelteKit helpt je goed bij het bouwen van webapplicaties door gebruik te maken van Svelte. Het biedt een gestructureerde manier om routes te beheren, gegevens op te halen en pagina's te renderen, met de mogelijkheid om zowel server-side rendering als statische generatie te gebruiken. SvelteKit is heel handig voor het maken van moderne en snelle websites.

**Verschil Svelte en SvelteKit**

Svelte is een javascript bibliotheek en SvelteKit is een framework die gemaakt is voor web applicaties gemaakt in Svelte

### eerste installatie

1. in mijn project omgeving type ik in de terminal als eerst `npm create svelte@latest [naam]`<br>
Dit creëert een folder met bepaalde onderdelen van SvelteKit.
2. om in die folder te komen type ik `cd [naam]`
3. in die folder doe ik `npm install` om vervolgens alle node packages te downloaden
4. `npm run dev` type ik als laatst om mijn local serverr te draaien om te testen of hij het doet

**volgende stap**

Het is de bedoeling dat we opnieuw met SvelteKit in een groepje een nieuwe squadpage maken.

## 5 september ontwerp maken

**figma schets**

Omdat ik nieuw was en nog niet idereen een ontwerp had besloten wij voor vrijdag een figma ontwerp te maken van de squad page. Uiteindelijk was het de bedoeling om de beste uit te kiezen

## 6 september ontwerp bespreken en data ophalen

**ontwerp**

na de workshop hebben wij uitleg gehad over het setup zetten van je project met SvelteKit. Na de workshop hebben we besloten om een aantal ontwerpen te combineren in 1.

**data ophalen**

Ik weet zelf nog niet helemaal hoe het werkt (ophalen van data vanuit directus), maar heb nu wel bepaalde sources met instructie die me wel hebben geholpen hoe het ongeveer werkt

[jelte's SvelteKit blog](https://archive.driezie.studio/post/quick-start-building-a-svelte-kit-project-with-directus)<br>
[directus in SveleteKit Guide (by directus)](https://docs.directus.io/blog/getting-started-directus-sveltekit.html)

## 11 september [data vanuit directus naar je webpage met SvelteKit]

bij de [eerste instalatie](https://github.com/J3SS3HVA/i-love-web/wiki/Journal-sprint-13#eerste-installatie) heb ik uitgelegd hoe je je eerste SvelteKit project setup zet.<br>
Hier laat ik zien hoe je op 2 manieren data kan fetchen vanuit directus.

**optie 1**

1. ga naar je SvelteKit folder in je project en doe de command `npm install @directus/sdk` Dit installed bepaalde packages voor directus.
2. maak een file `.env` file in de root van je project en zet daar de link van je directus omgeving in `PUBLIC_APIURL = https://fdnd.directus.app`.
3. In de libary folder maak je een `directus.js` file aan waarin je de directus package vanuit de node-modules importeert en de .env file.

voorbeeld code `directus.js`
```javascript
import { createDirectus, rest } from '@directus/sdk';
import { readItems, readItem, updateItem, updateUser, createItem, deleteItem } from '@directus/sdk';
import { PUBLIC_APIURL } from '$env/static/public';

function getDirectusInstance(fetch) {
  	const options = fetch ? { globals: { fetch } } : {};
	const directus = createDirectus(PUBLIC_APIURL, options ).with(rest());
	return directus;
}

export default getDirectusInstance;
```
4. maak een `+page.js` file voor je pagina en importeer de `directus.js` die vanuit de libary folder vandaan komt. Import ook de Directus package om de items te kunnen lezen. Daarna voor je pas de fetch uit en zet je daarbinnen de data Die je wilt gebruiken op je web page. In de voorbeeld code hieronder zie je dat ik de tribes, squads en personen wil ophalen.

`+page.js` voorbeeld code

```javascript
/** @type {import('./$types').PageLoad} */
import getDirectusInstance from '$lib/directus';
import { readItems } from '@directus/sdk';
export async function load({ fetch }) {
	const directus = getDirectusInstance(fetch);
	return {
		tribes: await directus.request(readItems('tribe')),
		squads: await directus.request(readItems('squad', {
			sort: ['name'],
		})),
		people: await directus.request(readItems('person')),
	};
}
```


 
