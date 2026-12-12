# Pizza Clicker

An idle game in the spirit of Cookie Clicker, about running a pizzeria in a town full of rivals, gossip and conspiracies. The whole game is one HTML file with no build step and no dependencies to install.

## How to play it

**On your own computer**

1. Download `index.html` (or clone the repo).
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge).

That's it. It works offline, except that the fonts fall back to system fonts without an internet connection.

**On the web with GitHub Pages**

1. In this repository on GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
3. After a minute the game is live at `https://<your-username>.github.io/pizza-clicker/`.

Any other static host works too (Netlify, Vercel, itch.io as an HTML game, a plain web server): upload `index.html`.

## Saving

Progress is saved automatically every 10 seconds to the browser's local storage, under the key `pizzaClicker.v1`.

- Saves belong to one browser on one device, and to one address. Playing from a file, from GitHub Pages and from another host gives three separate saves.
- Clearing site data or browsing in a private window wipes the save.
- While the page is closed, the pizzeria keeps baking at 10% speed for up to 24 hours. While it is open in a background tab, it catches up at full speed for up to an hour.
- **Reset** in the header wipes everything. **New location** is the prestige reset: you keep achievements, letters, the story and Nonna's recipes (+2% production each).

## What's in it

- **Baking:** click the pizza, then hire staff and buy ovens, scooters, food trucks, franchises, factories, cheese mines, pizza portals, a pizza university and a time oven. There are dozens of upgrades and rush orders to catch.
- **Signature pizza:** design your house special from sauce, cheese, up to 14 toppings and a bake level. The town rates it, and the rating adds to production or takes it away. Toppings unlock through supplier upgrades, trends change every few minutes, and combinations matter (ham with pineapple works; seafood with cheese does not).
- **Kitchen view:** chefs, helpers, delivery drivers, diners and customers who react to your pizza.
- **Town map:** it grows from Old Town into the Harbor, the University Quarter, Hillside Villas, the Industrial Park, the Airport and the Rift. Open branches for bonuses and perks, and click the yellow event markers for festivals, fires, brawls, smugglers and more.
- **Rivals:** seven pizzerias with their own personalities. They take customers from you based on their strength compared to yours, and they feud, ally, sabotage, blame each other, buy each other out and gossip.
- **Your options:** gifts, alliances, buyouts, dinners, bake-offs, rumours, brokering peace, and shadier things: fake reviews, sabotage, poaching, arson and framing someone else.
- **Conspiracies:** rivals secretly plot against you and against each other. Uncover the plots with spies, dinners and informants, then expose them, warn the target, bribe a member to defect, sabotage the plot, join it, or start your own.
- **Police heat:** crimes bring heat, and heat brings crackdowns, raids, seized property, nervous allies and eventually arrest.
- **Letters:** a ten-chapter story about Nonna's lost recipe pages, plus recurring characters (a grumpy neighbour, a girl who grows up wanting to be a chef, a food critic, a delivery driver, the town council, another you from another dimension), choices with consequences, fan mail and hate mail.
- **Achievements:** more than 100, each worth +1% production.

## Tips

- Cheap early wins: a margherita (sauce, cheese, about 4 basil, normal bake) rates well.
- Read reviews of your signature pizza closely. They tell you what to fix.
- Rivals' feelings toward each other are public in the "Who's who" table. Framing works best between rivals who already dislike each other.
- Keep heat under 50 unless you are ready for the consequences.

## Tech

One self-contained `index.html`: HTML, CSS and plain JavaScript, with an SVG town map and a canvas kitchen. Google Fonts (Lilita One, Inter, Kalam) load from the web when available.
