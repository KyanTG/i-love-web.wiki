## Inputs

input type="file" id="soundFile" accept="audio/*" /

input type="file" id="videoFile" accept="video/*" /

input type="file" id="imageFile" accept="image/*" /

Hiermee kan je bijvoorbeeld alleen audio kiezen bij een bestand uploaden.

https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/accept

## Supports

Met @supports kan je goed styling maken in CSS en als het niet gesupport word dan word het niet gebruikt. Dit is handig met wat nieuwere selectors in CSS. Als je meerdere dingen wilt supporten dan kan je na de () and toevoegen en dan de volgende ()

https://developer.mozilla.org/en-US/docs/Web/CSS/@supports


## DPR device pixel per ratio - belangrijk

## Image scaling and size

Avif / WebP is veel kleiner dan JPG maar is veel kleiner waardoor performance waarschijnlijk een stuk beter is. Avif is alleen een stukje mooier dan WebP. Je moet hier wel fallbacks voor gebruiken door. Code hieronder

### HTML

* picture
* source srcset="" type="image/avif"
* source srcset="" type="image/webp"
* img src="foto.jpg"
* /picture

je kan ook nog source media="(max-width: 500px)" srcset="image.avif" 

### CSS

background-image: url('duck.jpg')

### Fonts

* lineheight: 1.4
* fontsize: 16px / 1em
* max-width: 10-12 words or 55-75ch
* text-wrap: pretty = makes it prettier easy to read
* text-wrap: balance = makes it balanced so all rules are evenly long
