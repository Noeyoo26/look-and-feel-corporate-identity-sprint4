# Corporate Identity

Ontwerp en maak voor een opdrachtgever een website op basis van een bestaande huisstijl.

# Bloemenveld Frankendael – Veldverkenner

## Beschrijving
Voordat ik begon met het bouwen van de web-app, heb ik eerst in Figma een styleguide ontworpen. Daarna heb ik samen met mijn teamgenoten een gezamenlijke stylesheet gemaakt met onze gedeelde kleuren, typografie en light/dark mode, die ik vervolgens in mijn eigen project heb ingeladen. De app bestaat uit twee pagina's:

* **Veldverkenner (`index.html`):** Een kaartoverzicht van het bloemenveld met een pin op de kaart en een pop-up kaart onderaan met informatie over de geselecteerde plant (Witte Dovenetel).
* **Plantencollectie (`collectie.html`):** Een overzicht van planten op het veld (Witte Dovenetel, Paardenbloem, Madeliefje en Brandnetel). Elke kaart klapt open wanneer je erop klikt of met het toetsenbord op Enter/spatie drukt, zodat je de beschrijving en ecologische rol kunt lezen.

Tussen beide weergaven wissel je via de tabs bovenin of de navigatiebalk onderaan. Daarnaast past de vormgeving zich automatisch aan op de light- en dark-mode instelling van je apparaat.

<img width="400" height="auto" alt="Screenshot 2026-12-25 at 22 46 29" src="https://github.com/user-attachments/assets/2317ceb2-806c-402c-92cc-6567f83a9555" /> <img width="auto" height="438" alt="Screenshot 2026-12-25 at 22 47 01" src="https://github.com/user-attachments/assets/f1e8a0a6-c4a1-4466-bd82-8032958bdd39" />


 **Gezamenlijke styleguide:**
 **Live bekijken:** 
 
## Kenmerken

### HTML
* **Semantische structuur:** De pagina's zijn opgebouwd met `<header>`, `<main>`, `<nav>`, `<section>`, `<article>` en `<footer>`, zonder overbodige `<div>`-wrappers.
* **Native HTML voor interactie en toegankelijkheid:** De uitklapbare plantenkaarten op de collectiepagina werken met `<details>` en `<summary>`. Hierdoor zijn ze standaard bedienbaar met muis én toetsenbord.
* **Toegankelijke details:** Latijnse plantnamen hebben een `lang="la"`-attribuut voor screenreaders, afbeeldingen hebben beschrijvende `alt`-teksten (of `alt=""` bij decoratieve iconen) en verborgen hulpteksten maken gebruik van `.visually-hidden`.

### CSS
* **Gezamenlijke stylesheet & Cascade Layers:** In de `<head>` wordt eerst de gezamenlijke `styleguide.css` van ons team ingeladen (met `@layer styleguide`) en daarna mijn eigen `style.css`. Zo gebruik ik het gezamenlijke lettertype (`Montserrat`), de `.visually-hidden` class en het kleurenpalet, terwijl ik met eigen CSS zonder `!important` mijn layout kan bepalen.
* **Layout & Nesting:** De basisindeling van de app (`header`, `main`, `footer`) is opgebouwd met CSS Grid (`grid-template-rows: auto 1fr auto`). Binnen componenten gebruik ik Flexbox, CSS Nesting, `::before` voor de drag-handle en `:nth-of-type(odd)` om de plantenkaarten om en om te spiegelen.
* **Light & Dark mode:** Alle kleuren staan in Custom Properties (`:root`) en schakelen automatisch mee via `@media (prefers-color-scheme: dark)`.

## Bronnen

## Licentie

This project is licensed under the terms of the [MIT license](./LICENSE).
