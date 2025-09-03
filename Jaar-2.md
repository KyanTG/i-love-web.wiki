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


