# Truffle Shuffle

Praline memory games for learning the [Cardinal Chocolaterie](https://cardinal-chocolaterie.nl) collection.

Two games:

- **Name That Praline** (`trivia.html`) — see a praline image, pick its name from four choices, reveals description + allergens.
- **Allergen Swipe** (`swipe.html`) — Tinder-style: swipe right if the praline contains the shown allergen, left if not.

Pure static HTML/CSS/JS — no build step. Open `index.html` directly or serve the folder.

## Files

- `index.html` — landing page linking to both games
- `trivia.html`, `swipe.html` — the two games
- `pralines.json` — parsed praline data (name, Dutch name, image, description, allergens)
- `images/` — praline photos
