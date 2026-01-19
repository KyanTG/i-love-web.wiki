# Filtering

Als je alle filter opties wilt vinden 

https://directus.io/docs/guides/connect/filter-rules

Als je alle namen die beginnen met D wilt

https://fdnd.directus.app/items/person?filter[name][_starts_with]=D

Als je alle namen die niet met de K beginnen wilt

https://fdnd.directus.app/items/person?filter[name][_nstarts_with]=K

Mensen uit de squad die vroeger dan 2000 geboren zijn 

https://fdnd.directus.app/items/person?filter[squads][squad_id][cohort][_eq]=2526&filter[birthdate][_lt]=2000-01-01

Mensen uit de squad die tussen 2 sdatums zijn geboren

https://fdnd.directus.app/items/person?filter[squads][squad_id][cohort][_eq]=2526&filter[birthdate][_between]=2000-01-01,2008_01_01




# SEO GEO & Performance Les Krijn


## SEO & Rich Snippets

- Lighthouse 100% Is haalbaar met een grote site. Ondanks dat je het weinig ziet.
- robots.txt is erg belangrijk, anders kan die niet gevonden worden. Ook voor SEO.
- Alt attributes zijn ook erg nuttig voor een hoge SEO score.
- Met meerdere talen belangrijk om hreflang te geven voor hoge SEO score.
- Itemscope Itemprop="mainEntity" Itemtype kan je onderwater extra data meegeven, dit is handig om extra mee te geven voor LLM's etc. Voorbeeld met vragen en antwoorden, reviews en nog meer. ( link voor meer informatie = https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/itemprop & https://developers.google.com/search/docs/appearance/structured-data/search-gallery )

## GEO & LLM's

- Mocht je ooit een klant hebben die specifiek iets met LLM's wil kan je binnen dit script zeggen wat er moet gebeuren. <script type="text/llms.txt">

## SEO & PERFORMANCE

- Mensen kopen sneller dingen op snellere sites ( als de producten goed zijn ). 
- Op google search control kan je kijken welke paginas het goed doen en welke paginas vaak worden laten zien. Ook kan je je eigen website opzoeken. ( https://search.google.com/search-console/welcome?utm_source=about-page )


## UX & PERFORMANCE

### Erg handig!

- https://www.speedcurve.com/features/performance-monitoring/
- https://www.speedcurve.com/web-performance-guide/ 



# Offerte naar Oplevering les Dorien

## Handig voor administratie:

- Moneybird

## Wat mag je op je bedrijf als kosten zetten om belasting af te trekken

- Laptop
- Fonts
- Kennis & Boeken & Software
- Rijkosten

## Hoe kom je aan **Projecten**

- Het allerbelangrijkste is netwerken! 
- Eerst bij een bedrijf werken en goede skills bouwen, en erna na 2 jaar langzaam opbouwen naar ZZP.

## Wat wil de opdrachtgever ECHT

- Als je geen kantoor hebt kan je afspreken in kantoor voor wat de opdrachtgever wilt.
- Communicate is key bij freelancen!
- Het is ook veel samenwerken met opdracht zodat je niet in de knoop komt kwa tijd.
- Goede offerte, hoe grotere opdracht hoe uitgebreider vaak.

## Offerte

### **Scope**: Wat valt er binnen de opdracht?

**Server**: Kosten ervan bijzetten en bepalen hoe groot, in overleg met de opdrachtgever.
**CMS**: Laten zien wat je gaat gebruiken zodat de opdrachtgever het weet, ook een goed CMS systeem zodat de klant nog dingetjes kan aanpassen.
**De website**: Alles wat erinzit met beschrijving ervan zoals filtersysteem en de functie.

### Begroting

- Bij inschatting van kosten een tijdrange geven per onderdeel, ook verschillende kosten ( laag & Hoog ) aan hoe lastig het is.


### Handig is ook om eigendom van code te zetten in offerte.

### Altijd meer uur rekenen dan nodig in een opdracht, omdat je ook je pensioen moet regelen. Dus stel je denkt 20 uur werk eraan reken dan 30/40 uur. En als ze bieden om bijvoorbeeld tussen de 4 / 8k te betalen, probeer dan altijd zo hoog mogelijk te rekenen.

### Als je begint net na de opleiding reken dan minimaal 50 per uur. Ook praat je als ZZPer ex btw dus dat komt er nog bovenop. Bij hoge bedragen en grote opdrachten 50/50 dus half van tevoren half erna.

# CSS Frameworks talk Krijn

## Grote CSS problemen

- Scope
- Naming Things
- Volgorde
- Cascade
- Selectors & Speciafity
- Gebrek aan imports/partials/functions
- Variabelen / custom props
- Vendor prefixes
- "Geen Programmeertaal te beperkt"
- Cross-browsers support
- Oude CSS terugvinden


## Wat voor "CSS" is er

- De dingen hieronder zijn preproccessors die andere soort extra functies hebben ivm CSS, dit word dan automatisch berekend naar gewone CSS want browsers kunnen alleen CSS herkennen.
- een of meerdere van onderstaande dingen ga je tegenkomen op je Stage!!! Dus kijk dan in de documentatie van onderstaande onderdelen. Je kan dit ook samenvoegen.

### SASS 
### {LESS}
### Stylus
### Bourbon
### Susy
### BEM
### ITCSS
### SMACSS
### CUBECSS

- Ook heb je normalize.css dit ga je tegenkomen! Het is een soort standaard stylesheet.

## CSS frameworks / UI toolkits

### Bootstrap 
### Bulma
### Foundation
### ShadCN ( groot in react )

## Utility first frameworks 

### Tachyons
### Tailwindcss

## CSS in JS ( ook wel hell )

### StyledComponents
### StyleX

## CSS Tools 

### PostCSS ( compiler wat het meer ondersteund maakt op browsers die bepaalde css nog niet ondersteunen, dit zit ookal standaard in Sveltekit! )
### LightningCSS 
### CSSNano

## Build Tools

### Vite ( zit al in sveltekit automatisch )
### Grunt
### Gulp
### WebPack
### Rollup.js

## Global Styles

### Sveltekit :global()
### Vue <style scoped>
### Astro <style is:global>
### E11TY <style webc:scoped>

- allemaal hetzelfde maar toch net anders in werking 

## CSS Standaarden 

- Allemaal bruikbaar!!! en te vinden op MDN!!!

### @scope ( Erg handig! voor global styling zonder frameworks )
### Custom Props
### @layers 
### if() ( nog limited functie )

## Uitdaging ( CSS & JS )

### Vaak een zooitje
### Check altijd package.json laatste versie altijd belangrijk! & Documentatie daarvan
### Hou het simpel, dus gewoon met standaarden als het kan.
### Denk forwards & Backwards compatibility ( ke hebt daarbij Progressive Enhancement nodig )

