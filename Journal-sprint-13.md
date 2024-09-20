# Mijn journal van sprint 13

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
5. als laatst stop je in je `+page.svelte` de data erin die je wilt gebruiken. in de code zie je dat ik de naam, achternaam en foto van elke person wil gebruiken

`+page.svelte` hij kijkt hier of person.data aanwezig is. als dat zo is gaat hij voor elk persoon de naam, achternaam en foto inladen. Als dat niet zo is geeft hij een melding met dat er geen data is.
```javascript
<script>
 /** @type {import('./$types').PageData} */
    export let data;
</script>
<section class="list">
    {#if data.people}
        {#each data.people as person}
        <article>
            {#if person.avatar}
                <img alt="Foto van {person.name}" src="{person.avatar}">
            {:else}
                <img alt="Placeholder" src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBwgHBgkIBwgKCgkLDRYPDQwMDRsUFRAWIB0iIiAdHx8kKDQsJCYxJx8fLT0tMTU3Ojo6Iys/RD84QzQ5OjcBCgoKDQwNGg8PGjclHyU3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3N//AABEIALcAwwMBIgACEQEDEQH/xAAbAAEAAgMBAQAAAAAAAAAAAAAABAUBAgMGB//EAC4QAQACAQIEBAQGAwAAAAAAAAABAgMEEQUhMVESEyJBUmFxkSNCgaHB0TIzkv/EABcBAQEBAQAAAAAAAAAAAAAAAAABAgP/xAAWEQEBAQAAAAAAAAAAAAAAAAAAARH/2gAMAwEAAhEDEQA/APoIDo5gAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAM+G3wz9gYAAAAAAAAAAAAAAAAAAAAB202nvqL+GnKI627A548d8t4pjrNrT7QstPwusbTntvPw16fdM0+DHp6eHHH1n3l1ZtakaY8OPF/rx1r9IdN2BFa3pTJG16Vt9Y3Rc3DcF+dN8c/LnH2TAFFqNFmwbzMeKnxVR3pULV8Ppl3ti2pft7S1KzYpx0vgy0tNbY7bx8mFRoAAAAREzMREbzPtAt+F6etMUZpje9uk9oKRAjRamY38mdvnMOF6Wpaa3rNZj2mHpEfW6euowzy9dY3rP8M61iiAaZAAAZpW17xSkb2mdogHTTYL6jLFKfrPaF7hxUw44pSNoj92mk09dNiisc7TztPeXZm1qQARQAAAAAAAHmgG2AABe8PvF9Jj2/LHhn9FE7abU5NNfenOJ61npKVYv2uW8Y8dr26VjdBjiuPbnivE9o2Q9XrL6n07eGkflj+UxdRgGmQABbcM0vl0868eu0emO0InDtN5+XxWj8OnX5z2XSWtSADKgAAAAAAAAAKu3Cr/lzVn612Rs2iz4udqbx3rzXoupjzQvdRo8OfeZr4b/FVVanSZdPO9o8VPa0LqYjgKgAAAA2x0tlyVpSN7WnaGq34ZpvLx+bePXaOXyhKsSsGKuDFXHXpHWe8ugMtAAAAAAAAAAAAAABMRMbTG8ACs1nDtt76ePrT+la9Kh63Q1z73x7VyftZZUsUwzatqWmtomLR1iWGmQEjR6W2pv2pH+VgdOHaXzr+ZePw6z/ANSuWKUrjpFKRtWOkMsWtyAAAAAAAAAAAAAAAAAAAAI+r0mPUxz9N46WhXW4bqInaPDaO8SuRdTFZg4XO++e0bfDX+1lSlcdYrSsVrHSIZE1cAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAf/9k=">
            {/if}
            <h2>{person.name}</h2>
            <p>{person.bio}</p>

            <a href="/person/{person.id}">Ga naar de pagina van {person.name}</a>
        </article>
        {/each}
    {:else}
        <!-- This will show if no people are available -->
        <p>No data available</p>
    {/if}
</section>
```
<hr>

**optie 2**

Deze methode is iets korter en je hebt niet de directus package nodig

1. maak in de libary folder een `fetch-json.js folder`

```javascript
export default async function fetchJson(url, payload = {}) {
    return await fetch(url, payload)
      .then((response) => response.json())
      .catch((error) => error)
  }
```
2. maak een `+page.server.js` file aan in de routes folder een stop de code erin die hieronder staat

Hier import je de `fetch-json.js` file van de libary folder en vervolgens haal je de data op met een variable die de enpoint heeft van de data die je wil ophalen. In dit voorbeeld haal ik alleen de persoon op met id nummer 15. Daarna controleert hij of er wel of geen data aanwezig is en voert hij het volgende uit.
```javascript
import fetchJson from "$lib/fetch-json";
import { error } from '@sveltejs/kit';

export async function load({ params }) {
const id = 15; 
const url = `https://fdnd.directus.app/items/person/?filter={"id":{"_eq":${id}}}`;


  const response = await fetchJson(url);

  // If the persons array is empty, throw a 404 error
  if (!response.data || response.data.length === 0) {
    throw error(404, `Person with ID ${params.id} not found`);
  }

  return {
    persons: response.data,
  };
}
```
3. als laatst stop je de dingen erin die je van de opgehaalde data hebt opgehaald. De code hieronder zie je tot nu toe dat ik alleen de naam en id nummer gebruik

```javascript
<script>
    export let data
  </script>
  
  <main>
    {#if data && data.persons && data.persons.length > 0}
      <h1>{data.persons[0].name}</h1>
      <h2>{data.persons[0].id}</h2>
    {/if}
  </main>
```
 
** aantekeningen van vandaag**

Tijdens de workshop hadden we ook kleine trucjes over css gezien en hoe je client side animations kan maken.

```
progressive:

parent element scroll snap: x mandatory

Child element: scroll-snap-align: center;

```
Buiten dat heeft justus laten zien hoe je gebruik kan maken van de Svelte animation libary. Hier is een link met verschillende effecten die Svelte heeft [svelete transitions](https://svelte.dev/docs/svelte-transition).<br>
Je kan altijd met een klein stukje code altijd nog de animation zelf aanpassen.

## 13 september eerste We love Web & Taak verdeling in project board

**We love web  van Vasilis van Gemert**

In deze we love web praat Vasillis over wat hij vind van het web. In deze presentatie heft hij verteld hoe leuk hij het web vind en wat je er allemaal in kan maken. Ook heeft hij een paar van zijn eigen projecten laten zien waarbij hij klokken heeft gemaakt met de meest unieke styling en animaties.

**aantekeningen**

```
_**Achtergrond:**_ maakte in de jaren 90 dingen van hout. 
Nu maakt hij dingen op het web en discorverd nieuwe ode technieken

Fav website:
[Love Nonsense] heeft het gemaakt om onzinnige dingen te verzinnen. 
Kenmerken: Hij gebruikt verschillende mini monsters. Het is een font Die per letter bestaat uit verschillende monsters en voeren verschillende acties uit als je op andere letters klikt.

Andere hobbie buiten het web klokken maken: 
zelf een page gemaakt die een grote klok heeft, ook verteld hij over hoe precies wij Nederlanders zijn als het gaat om tijd.
Verschillende klokken: verschillende klokken met unieke stijlen en een beeld van een klok hoe hij eruit zal zien als een dag 10 uur heeft. Buiten dat laat hij zien wat de limits zijn van het web en dat wij als front-enders er gebruik van moeten maken in de praktijk.

Vertellen over toegankelijkheid:
het nieuwe gebouw is een goed voorbeeld van toegankelijkheid. Iedereen kan overal komen. Of je nou blind bent, rolstoel of iets anders. Voorbeeld van de rolstoel is dat er een bel is die een deur opent alleen voor hun waar ze makkelijk doorheen kunnen. Vervolgens een lift die hem naar boven brengt. Dit is een voorbeeld om als ontwerper dat je ook op het web rekening houd met andere mensen.

Screen reader op website:
example video werd er getoont met hoe een blind persoon door het web heen gaat. Wat het grote verschil is is dat voor een blind persoon veel meer tijd kost om naar de pagina te gaan die hij zoekt.

```

**Componenten opdracht**

Na het weghalen van de backgrounds van elke mugshots ben ik begonnen met het maken van de footer component. Componenten in SvelteKit zijn Ongeveer hetzelfde als partials in node.js.

**instructie voor components**

1. maak een component file in de libary folder en import de file in je squadpage.

Zo import je een component in je squadpage

```javascript
import Card from '$lib/card.svelte'; // Voorbeeld footer import
```
2. in je squad page moet je ook aangeven op welke positie je je component wilt zetten. 

de `<Footer/>` is eigelijk de SvelteKit versie van de include code (include is van node.js)
```html
<section class="list">
    {#if data.people}
        {#each data.people as person}
        <Card {person}/>
        {/each}
    {:else}
        <!-- This will show if no people are available -->
        <p>No data available</p>
    {/if}
</section>

<Footer/> 
```

3. nu je dat hebt gedaan kan je werken in je component

## 16 september Prioriteit & Epic en (user)stories. 


**We hebben vandaag geleerd over Epic's en (user)stories**

Hier heb ik wat aantekeningen die een voorbeeld laat zien van die 3

```
If you wanna change your life you should change your priorities

Voorbeeld van epics en stories

Een nieuwe e- commerece website lanceren
•	Een winkelmandje toevoegen
•	Betalingsmogelijkheden toevoegen\
•	Een klantenserviceportal toevoegen

Een bestaande website verbeteren voor..
•Website sneller maken 

•De website gebruiksvriendelijker maken

•De website toegankelijker maken


Voorbeelden van user stories
•Als bezoeker, wil ik producten in mijn winkelmandje kunnen doen om overzicht te houden wat ik aanschaf.

•Als bezoeker, wil ik producten kunnen verwijderen uit mijn winkelmandje als ik iets gevonden heb wat beter past bij wat ik nodig heb

•Als bezoeker, wil ik overzicht houden op het uit te geven bedrag zodat ik het gevoel heb 


```

Ook hebben we geleerd over `Planning poker`. Met planning poker kan je tasks & issues een moeilijkheidsgraad geven. hoe hoger het getal, hoe moeilijker het is.

## 18 september wrap up sprint 13

Het einde van deze sprint is aangekomen en nu is het ons de taak om de puntjes op de i te zetten.

Hier zijn de aantekeningnen die justus samen met de klas heeft gemaakt waarin alle benodigheden in zitten voor het klaar zetten van je project aan een gebruiker of opdrachtgever

```
Hoe lever je een project op?
Refactored Code: gestructureerde code (conventies), semantiek, geen commented code, geen console.log(), goede tabs.
 
Readme.md: Kenmerken, live link, screenshot(s?), Instructies (uitleg over het gebruik), Installatiehandleiding, CMS Uitleg, Huisstijl (of waar die te vinden is), bijdragen? (hints voor volgene dev-teams), gebruikte bronnen, badges met gebruikte technologie,
 
Live zetten: Github pages, Vercel, Netlify, onrender
 
Bedrijven die mij aanspreken 
Voorhoede
Acces dash (Future Ready)
Delloitte
redpers

```

## 20 september einde sprint (squadpage en profile card)

De squad page is oficieel klaar. Tussen 13:00 en 14:00 hebben we als team onze squad page laten zien aan iedereen van leerjaar 1 & 2.

**bewijsmateriaal voor elk indicator**

1 van de laatste opdracht die wij kregen binnen het team is bespreken wat goeie bewijs materiaal kan zijn per indicatoor en hoe je je bewijsmateriaal goed kan verwerken in portflow.

Hier zie je hoe we dat binnen het team hebben gedocumenteerd 

```
## 1. Methodisch handelen

**3.1.1 Richt in overleg projecten in volgens de development-lifecycle.**

* [Projectboard](https://github.com/users/Jesse-Kramer/projects/10)
* [ReadMe](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/blob/main/README.md)
* Wiki georganiseert houden
* [Programmeren (code conventies)](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/wiki/Code-conventies#html)
* Design
* [Issues](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/issues)
* Ontwerpen
* Per DLC een label toevoegen aan projectboard.


**3.1.2 Combineert onderbouwd principes, standaarden en best-practices op het gebied van frontend design en development om een oplossing voor een opdrachtgever te realiseren.**

* [Code conventies](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/wiki/Code-conventies#code-conventions-en-afspraken)
* Huisstijl
* Opbouwen van Svelte

**3.1.3 Houdt rekening met belangen van eindgebruikers, valideert door middel van testen en verwerkt testresultaten.**

* [HTML Validator](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/issues/24)
* [Lighthouse](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/issues/21)
* [JS on/off](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/issues/21)
* [Browser Test](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/issues/22)
* Perceived performance
* Accessibility

--------

## 2. Samenwerken


**3.2.1 Organiseert samenwerking en signaleert verbeterpunten op gebied van efficiëntie en effectiviteit.**

* [Teamcanvas](https://gyazo.com/a7a910a2688ea483af56542e85ca943e)
* [Projectboard](https://github.com/users/Jesse-Kramer/projects/10)
* [Issues](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/issues)
* Kampvuursessie

**3.2.2 Draagt verantwoording voor eigen resultaten, benoemt teamresultaten en informeert belanghebbenden over de voortgang.**

* [Projectboard](https://github.com/users/Jesse-Kramer/projects/10)
* [Issues](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/issues)
* [Teamcanvas](https://gyazo.com/a7a910a2688ea483af56542e85ca943e)
* Teams

**3.2.3 Kan omgaan met diversiteit binnen teams en handelt respectvol naar anderen.**
* Pokerplanning
* Teamcanvas
* Feedback geven/krijgen en verwerken in issues

-----


## 3. Communiceren

**3.3.1 Luistert, vat samen, verifieert en vraagt door tot een boodschap helder is.**

* [Pullrequests](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/pulls?q=is%3Aclosed)


**3.3.2 Kan ontwerpkeuzes, eigen ideeën en producten overtuigend overbrengen aan belanghebbenden.**

* [Ontwerpen](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/wiki/Idee%C3%ABn-&-ontwerpen)
* [Code conventies](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/wiki/Code-conventies#code-conventions-en-afspraken)

**3.3.3 Documenteert op professionele wijze en bespreekt voortgang binnen het team.**
* Commit messages
* Standups
* [ReadMe](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/blob/main/README.md)
* Kampvuursessie
* Comments

## 4. Probleemoplossend vermogen
**3.4.1 Analyseert een vraag, signaleert knelpunten en kiest onderbouwd een oplossingsrichting.**
* [Issues](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/issues)
* Pokerplanning

**3.4.2 Schetst om gedachten en processen te verkennen, abstracte begrippen over te brengen en de oplossingsrichting inzichtelijk te maken.**

* 

```

<hr>

**kampvuur sessie** 

Als laatst hebben we nog met het team een kampvuur sessie gemaakt. In de kampvuur sessie bespreken we in het algemeen en per persoon wat er goed ging en wat niet.

- Wat ik goed deed is dat ik open staat om mensen te helpen als ze niet weten wat ze moeten doen
- Wat ik beter kan doen is opdrachten beter doornemen. ik ga er vaak te snel doorheen en mis vaak belangrijke informatie

[kampvuursessie](https://github.com/Jesse-Kramer/your-tribe-for-life-squad-page/wiki/Kampvuursessie)
