# Website concepts

Four scroll-driven websites designed and built by [Daksh Jain](https://dakshjain-indol.vercel.app/).

**See them live: https://anbauj.github.io/website-concepts/**

| Site | What happens as you scroll |
|---|---|
| [Pizza cafe](https://anbauj.github.io/website-concepts/pizza-cafe/) | A candlelit 3D table that serves one dish at a time as you scroll. |
| [Coffee bar](https://anbauj.github.io/website-concepts/coffee-bar/) | An iced coffee builds itself as you scroll, then a menu and an aim game take over. |
| [Trampoline park](https://anbauj.github.io/website-concepts/trampoline-park/) | A pair of socks bounces through the park, and the ticket price adds up as you choose. |
| [Handmade shivlings](https://anbauj.github.io/website-concepts/parad/) | A walk through a carved temple that ends in a ready-to-send enquiry. |

![Pizza cafe concept](pizza-cafe/preview.jpg)

## How they are built
- One HTML file per site: plain HTML, CSS and JavaScript, with no build step.
- The pizza cafe, coffee bar and trampoline park draw their 3D scenes with [three.js](https://threejs.org) (WebGL 2). The shivlings site uses the 2D canvas.
- Sounds are made in the browser and stay off until you turn them on. Animation is reduced for people who ask their device for less motion.

## Good to know
Business names, people's names and contact details are hidden. Menus, prices and opening hours are for illustration. No orders, bookings or messages are sent.

## Run them on your computer
```
python -m http.server 8091 --bind 127.0.0.1
```
Then open http://localhost:8091/. The pages load fonts from Google Fonts and three.js from jsDelivr, so they need the internet.

## Credits and rights
Pizza photo by Giona Mason and table photo by Street Donkey (Pexels); other food photos from Unsplash. Music in the pizza cafe: "Carol of the Bells" by Mykola Leontovych.

© 2026 Daksh Jain. Please ask before reusing the designs or code: djain_btech23@thapar.edu
