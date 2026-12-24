# Box Office Ledger

A single-page movie box office tracker. No build step, no dependencies: open `index.html` in a browser.

## Views

- **All-time** – top 25/50/100 films by worldwide, domestic (US & Canada) or international gross, with title search and an inflation toggle (2025 dollars, by US CPI).
- **By year** – top 10 for every year: worldwide 1980–2026, plus South Korea, India, China and Japan 2010–2026.
- **By country** – all-time top 10 for 14 markets, each in its own currency or in tickets sold, as that market reports it.
- **Inflation-adjusted** – US & Canada all-time chart by estimated tickets sold × an adjustable average ticket price.
- **Higher or Lower** – a movie guessing game: two films, one question (IMDb rating, release year, worldwide gross or runtime). Streak mode (the winner stays for the next round, or pick Two new films for a fresh pair each time; each style keeps its own best), a daily five that's the same for everyone each day, and Release order, where you drag (or move with arrows) five films into the order they came out. Timeline deals one film at a time to place on your own growing timeline, ordered by release year or by IMDb rating (each keeps its own best); Show Me the Money! is the same game ordered by worldwide gross, with grosses within 5% of each other counted as a tie; one miss ends the run. Directors and Actors are the same timeline game with people instead of films, ordered by number of films, lifetime worldwide box office, competitive Oscar wins or debut year; their figures are rough, compiled to late 2025, so close calls count either way. Streak, Release order, Timeline and Show Me the Money! can also be played with just one set of films: Kids, Horror, Action, Superhero or Christmas, each with its own bests (the sets live in `TH`; the Daily five always uses the original 388 films). Its 1,425 films (the 1,000 added in December 2026, and 37 earlier additions, are marked `x:1`; `vb:1` marks a worldwide gross checked against Box Office Mojo) live in the `F` constant in the game's own `<script>` block, and the people in `DIRS` and `ACTS`.

## Data

All figures are embedded in `index.html` (the `RAW`, `MKRAW`, `C` and `ADJ` constants). They were compiled from public trackers (Box Office Mojo, The Numbers, Maoyan, Eiren, KOBIS, CNC and others) and are approximate. The 2025 and 2026 films and the country charts were last updated on December 24, 2026, from Box Office Mojo, The Numbers, Maoyan, KOBIS, Kogyo Tsushin, Bollywood Hungama and the box office lists on Wikipedia; Mexico and Brazil use ticket counts reported from Canacine and Filme B. Values marked `~` are estimates. Corrections welcome.
