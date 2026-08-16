# Portfolio Web Personale — Arianna Frangiosa

Portfolio personale realizzato come progetto finale del corso HTML e CSS.

Il sito presenta il mio percorso formativo e professionale, le competenze sviluppate e una selezione dei progetti realizzati durante il Master in Growth Marketing & Generative AI.

## Tecnologie utilizzate

- HTML5
- CSS3
- Sass
- Bootstrap 5
- Flexbox
- CSS Grid
- GitHub
- GitHub Pages

## Struttura del sito

Il progetto è composto da tre pagine principali:

- `index.html` — Home, presentazione personale, percorso, competenze e portfolio.
- `cv.html` — Curriculum Vitae realizzato interamente in HTML.
- `contatti.html` — Pagina dedicata ai contatti con form e campi obbligatori.

Il progetto comprende inoltre:

- `css/` — contiene il file sorgente `style.scss` e `style.css` generato tramite Sass.
- `img/` — contiene immagini, logo, favicon e copertine dei progetti.
- `progetti/` — contiene i PDF collegati alla sezione Portfolio.

## Sass

Sass viene utilizzato come sorgente effettiva degli stili del sito.

Il file `style.scss` contiene variabili, mixin, nesting, media query e le regole di stile utilizzate nelle tre pagine.

Il CSS finale viene generato tramite compilazione Sass:

```bash
sass css/style.scss css/style.css