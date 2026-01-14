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


