# Movies

Live at https://zachzc3.github.io/movies/ (formerly Box Office Ledger).

Movies first, box office second: a wall of film posters with the money behind them. No build step, no dependencies: open `index.html` in a browser.

## Views

- **Browse** – the front page: a featured film that changes daily, then poster shelves (top rated, new, Oscar winners, genres, decades, hits from South Korea, India and Japan).
- **All movies** – every film on the site on one wall, filtered by genre and decade and sorted by IMDb rating, year, box office or title. The search box in the header covers titles, directors and leading actors.
- **Film sheet** – pick any film anywhere for its poster, story, director, cast, genres, box office and similar films. Each has its own link (`#movie/inception-2010`).
- The box office views below show posters by default; **Chart** switches back to the long bars.
- **All-time** – top 25/50/100 films by worldwide, domestic (US & Canada) or international gross, with title search and an inflation toggle (2025 dollars, by US CPI).
- **By year** – top 10 for every year: worldwide 1980–2026, plus South Korea, India, China and Japan 2010–2026.
- **By country** – all-time top 10 for 14 markets, each in its own currency or in tickets sold, as that market reports it.
- **Inflation-adjusted** – US & Canada all-time chart by estimated tickets sold × an adjustable average ticket price.
- **Higher or Lower** – a movie guessing game: two films, one question (IMDb rating, release year, worldwide gross or runtime). Streak mode (the winner stays for the next round, or pick Two new films for a fresh pair each time; each style keeps its own best), a daily five that's the same for everyone each day, and Release order, where you drag (or move with arrows) five films into the order they came out. Timeline deals one film at a time to place on your own growing timeline, ordered by release year or by IMDb rating (each keeps its own best); Show Me the Money! is the same game ordered by worldwide gross, with grosses within 5% of each other counted as a tie; one miss ends the run. Directors and Actors are the same timeline game with people instead of films, ordered by number of films, lifetime worldwide box office, competitive Oscar wins or debut year; their figures are rough, compiled to late 2025, so close calls count either way. Streak, Release order, Timeline and Show Me the Money! can also be played with just one set of films: Kids, Horror, Action, Superhero or Christmas, each with its own bests (the sets live in `TH`; the Daily five always uses the original 388 films). Its 1,425 films (the 1,000 added in December 2026, and 37 earlier additions, are marked `x:1`; `vb:1` marks a worldwide gross checked against Box Office Mojo) live in the `F` constant in the game's own `<script>` block, and the people in `DIRS` and `ACTS`.

## Data

Posters, people and genres are in `films.js`, one line per film, keyed `"Title|year"` to match the titles in `index.html`. Posters are the lead images of each film's Wikipedia article, loaded from Wikimedia; cast, directors and genres come from the Movie Map project's data, or Wikidata for films it lacks, except that the game's hand-made sets decide what counts as horror, superhero or Christmas. A film with no line there still works and gets a coloured title card in place of a poster. Film summaries are fetched from Wikipedia when a film is opened.

All box office figures are embedded in `index.html` (the `RAW`, `MKRAW`, `C` and `ADJ` constants). They were compiled from public trackers (Box Office Mojo, The Numbers, Maoyan, Eiren, KOBIS, CNC and others) and are approximate. The 2025 and 2026 films and the country charts were last updated on December 24, 2026, from Box Office Mojo, The Numbers, Maoyan, KOBIS, Kogyo Tsushin, Bollywood Hungama and the box office lists on Wikipedia; Mexico and Brazil use ticket counts reported from Canacine and Filme B. Values marked `~` are estimates. Corrections welcome.
