# Teknisk dokumentation for Tema 8 gruppeprojekt

## Projektstruktur:

Beslut, hvordan I vil organisere jeres projekt – struktur for mapper og filer.

- Hvordan organiserer I billeder, fonte og andre ressourcer?
- Hvor placerer I boilerplate?(fx CSS- og JavaScript-filer, der bruges på tværs af projektet)
- Hvor placerer I HTML, CSS- og JavaScript-filer til fx detaljevisning og listevisning?

Svar:
Vi organiserer vores arbejde i undermapper i projektet for at holde filerne overskuelige og nemme at finde. Vi placerer fx billeder i en mappe kaldet images og fonte i en mappe kaldet fonts.

Boilerplate-filer placeres i de relevante undermapper, så de kan genbruges på tværs af projektet.

Vores hovedsider som index.html, productlist.html og product.html ligger i rodmappen, mens deres tilhørende CSS- og JS-filer placeres i undermapperne css/ og js/ med navne, der matcher siden, fx productlist.css og productlist.js.

---

## Navngivning:

Beslutte hvordan i vil navngive filer og mapper for at sikre en ensartet struktur og undgå forvirring.

- Hvordan navngiver I filnavne? (fx små bogstaver, ingen mellemrum, brug af - eller \_)
- Hvordan sikre I at det er til at forstå hvilke HTML-, CSS- og JavaScript-filer der høre sammen?

Svar:
Vi har valgt at navngive filerne ens, så når vi fx laver en side kaldet index, navngiver vi filerne index.html, index.css og index.js. På denne måde sikrer vi, at alle forstår, hvilke filer der hører til hvilken side. Derudover navngiver vi filerne med små bogstaver og uden mellemrum.

---

## Link til scripts:

- Hvor placerer I script referencer i HTML'en? (fx i <head> med defer attribute, eller sidst i <body>)

Svar:
De fleste af vores scripts er placeret i <head> med en defer attribute. Der er dog lige 3 scripts som står i vores <header> da den bliver brugt til vores burger-menu på mobilen - hertil er der ikke nogen defer.

---

## Git branches:

- Hvordan navngiver I branches, så alle kan forstår hvem der arbejder i branchen og på hvad?(fx feature-lotte-formular)

Svar:
Vi navngiver branches med små bogstaver og bruger "\_" mellem ord, hvis vores branchenavn består af flere ord.

---

## Arbejdsflow:

- Hvordan fordeler I arbejdet, så I undgår at flere arbejder i de samme filer samtidigt?
- Hvordan sikrer I, at commit-beskeder er beskrivende?
- Hvordan kommunikerer i om ændringer i main branchen når feature merges?

Svar:
Vi startede med at fordele arbejdet, så der ikke opstod konflikter i filerne. Emily stod for footeren; hun lavede den først i et separat dokument og indsatte den derefter i projektet. Louise stod for headeren og lavede den direkte på projektet via en branch.

Da footer og header var færdige, begyndte vi at fordele siderne index, productlist og product. Her tog tre af os hver en side og stod ansvarlige for den. På den måde sikrede vi, at flere ikke arbejdede i de samme filer samtidigt.

Vi har ikke lavet en formel aftale om, hvordan commit-beskederne skal være beskrivende, eller hvordan vi håndterer ændringer i main-branchen, men vi har alligevel kunnet forstå alles commits og ændringer, så det har ikke givet os problemer.

---

## Kode:

- Hvordan skriver i funktioner i JavaScript?(fx med function keyword eller som arrow functions)
- Beslut hvilken CSS selector i benyttes til referener i henholdsvis CSS og JavaScript(fx. id'er til JavaScript og Classes til CSS)
- Skal filer have korte forklaringer som kommentarer?

Svar:
Et eksempel på en arrow function vi har brugt er i vores productlist.js:

```Javascript
categories.forEach((cat) => {
cat.addEventListener("click", () => {
const category = cat.dataset.category;
h1.textContent = cat.querySelector("p").textContent;
loadCategory(category);
});
```

Her bruges arrow functions til både forEach og click-eventet.

Ift hvilken css selector vi benytter, så har vi i css brugt classes, mens vi til javascript har brugt både classes og id.

---

# Funktionalitet

Dette afsnit skal forklare hvad I konkret har arbejde med, for at udvikle websitet. Tænk over hvilke interaktioner brugeren kan foretage på sitet? Eller hvordan websitet håndterer og præsenterer data? Eksempler på funktionalitet, der kan beskrives:

- Hentning af produkter fra API.
- Filtrering af produkter baseret på brugerens valg.
- Dynamisk visning af produkter i HTML.

Brug korte beskrivelser, som i eksemplerne herover

Svar:
Vi har hentet vores produkter fra DummyJson API, så data automatisk kan vises på websitet uden at skulle opdateres manuelt. For at gøre det mere brugervenligt har vi implementeret sortering af produkterne fra højeste til laveste pris og omvendt, så brugeren hurtigt kan finde de produkter, de ønsker at se først.

Derudover kan brugeren filtrere produkter ved at vælge forskellige kategorier, hvilket opdaterer siden dynamisk uden at genindlæse hele siden. Produkterne vises dynamisk i HTML, hvor information som titel, pris, rabat og tilgængelighed (fx “Udsolgt”) præsenteres på en overskuelig måde.

På denne måde kombinerer websitet interaktivitet, brugervenlighed og realtidsdata, så brugeren får en intuitiv oplevelse af produktoversigten.

---

# API endpoints

Dette afsnit skal liste de endpoints fra API'et i har benyttet:

- (fx. https://dummyjson.com/products)

Svar:
Vi har brugt følgende endpoints fra DummyJson API’et:
Til at hente vores produkter: https://dummyjson.com/products/category/${category}
Når brugeren klikker på en kategori, så kalder den på endpointet "category"

---

# Dokumentation af Funktion

Dette afsnit skal beskrive en funktion I selv har udviklet. Det kunne eksempelvis være en funktion der generere en listen over fx. produkter:

- Beskrivelse: Hvad gør funktionen? Hvordan spiller den sammen med resten af koden?
- Parametre: Hvilke input forventes (fx en værdi fra en dropdown eller URL'en)?
- Returnerer: Beskriv, om funktionen returnerer en værdi eller blot manipulerer DOM’en.
- Eksempel på brug: Indsæt funktions-koden herunder(der hvor koden er i eksemplet) og vis, hvordan funktionen kaldes:

```javascript
//funktionens kode:
function voresFunktion(sprog) {
  console.log(`${sprog} syntax highlighting`);
}
//hvordan funktionen kaldes:
voresFunktion("JavaScript");
```

Svar:
Vi har funktionen loadCategory, som henter produkterne fra DummyJson, når der klikkes på en kategori. Når brugeren vælger en kategori, opdateres websitet dynamisk, og funktionen kaldes med den valgte kategori som input. Produkterne vises derefter i HTML via funktionen showProducts. Funktionen samarbejder med resten af koden ved at opdatere variablerne allData og currentDataset, som senere bruges til sortering og visning af produkterne.

Det input der forventes at komme er navnet på den valgte produktkategori, fx "Bathroom".

Funktionen returnerer ikke en værdi. Den manipulerer DOM’en direkte ved at kalde showProducts og opdatere indholdet i productlistContainer.

```javascript
function loadCategory(category) {
  fetch(`https://dummyjson.com/products/category/${category}`)
    .then((res) => res.json())
    .then((data) => {
      allData = data.products;
      currentDataset = allData;
      showProducts(allData);
    })
    .catch((err) => console.error("Fejl ved hentning af produkter:", err));
}
```

Funktionen kaldes ved at skrive:
loadCategory("furniture");
Vi henter altså møbler ("furniture") fra API'et.

---
