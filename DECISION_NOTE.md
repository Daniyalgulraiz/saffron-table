# Decision note

My first goal was that a customer on a slow 3G phone can read the menu and order quickly. So the whole site is one small HTML file with its CSS and JavaScript inside it.

What I left out, and why:

- **Food photos:** they are usually the heaviest part of a page. This first version has none. Real photos can be added if they are compressed and lazy loaded.
- **Web fonts:** system fonts and Georgia need no download, so text appears at once.
- **Frameworks and libraries:** a menu filter only needs a few lines of vanilla JavaScript.
- **Slider and animations:** they use data and battery and delay the menu.
- **Embedded map:** an embedded Google Map loads a lot of extra code. A simple link opens the map only when the customer wants it.
- **Online cart and payment:** the restaurant takes orders on WhatsApp, so one clear button is enough.

The menu is real text, not an image, so prices are sharp and screen readers can read them. The menu still shows if JavaScript fails. Buttons are large for thumbs, keyboard focus is visible, and colours have strong contrast.
