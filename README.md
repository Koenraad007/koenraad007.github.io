# koenraad007.github.io

Persoonlijke website van **Koen Van Aken**, gehost via GitHub Pages op
[https://koenraad007.github.io/](https://koenraad007.github.io/).

De site is in de eerste plaats een **online cv**: een overzicht van opleidingen,
werkervaring, vaardigheden, talen en hobby's, met contactgegevens en een foto.
Het cv kan met één klik als PDF worden geëxporteerd (via de printfunctie van de
browser, met een aparte A4-printopmaak). Daarnaast is er een **Games**-pagina
met games uit openbare GitHub-repositories.

## Pagina's

| Route       | Bestand                         | Inhoud                                                 |
| ----------- | ------------------------------- | ------------------------------------------------------ |
| `/home/`  | `src/pages/home/index.astro`  | Het cv (standaardpagina, `/` verwijst hiernaar door) |
| `/games/` | `src/pages/games/index.astro` | Games uit GitHub en optionele uitgelichte links       |
| —          | `src/pages/404.astro`         | Foutpagina voor onbestaande adressen                   |

## Technologie

- [Astro](https://astro.build/): bij elke build wordt elke pagina omgezet naar
  gewone HTML. De gamespagina gebruikt JavaScript in de browser om games en
  metagegevens op te halen.
- Elke map of `.astro`-bestand onder `src/pages/` wordt automatisch een pagina.
- De navigatiebalk, `<head>`-tags en footer staan één keer in
  `src/layouts/BaseLayout.astro`.
- Eigen CSS zonder framework: algemene stijlen in `src/styles/global.css`,
  paginastijlen in een `<style>`-blok onderaan elke pagina (alleen geldig voor
  die pagina).
- Iconen van [Font Awesome Free](https://fontawesome.com/) (CC BY 4.0),
  rechtstreeks als inline SVG.

## Lokaal ontwikkelen

Vereist Node.js 22 of nieuwer.

```bash
npm install
```

```bash
npm run dev
```

De dev-server draait op [http://localhost:4321/home/](http://localhost:4321/home/) en herlaadt automatisch
bij wijzigingen.

## Inhoud van het cv aanpassen

- **Opleidingen, werkervaring, vaardigheden, talen en hobby's** — in
  [`src/data/cv.ts`](src/data/cv.ts). Opleidingen en jobs worden automatisch
  gesorteerd op einddatum (nieuwste eerst). Gebruik voor `timePeriod` het
  formaat `mmm jjjj - mmm jjjj` met Nederlandse maandafkortingen (`jan`, `feb`,
  `mrt`, …, `okt`, …) of `heden` als einddatum. Een fout in dat formaat laat de
  build mislukken met een duidelijke foutmelding.
- **Naam en contactgegevens** — in
  [`src/pages/home/index.astro`](src/pages/home/index.astro).
- **Foto en favicon** — in de map [`public/`](public/).

## Games toevoegen

De pagina `/games/` toont openbare repositories van `koenraad007` waarvan de
naam met `iogames-` begint en GitHub Pages ingeschakeld heeft. De link gaat naar
het *Website*-veld van de repo, of anders naar
`https://koenraad007.github.io/<repo>/`.

Je kunt ook losse links uitlichten door ze toe te voegen aan `featuredLinks` in
[`src/pages/games/index.astro`](src/pages/games/index.astro). De pagina leest de
metagegevens bij een bezoek uit de HTML van elke gelinkte pagina. Voor deze
browser-fetch moet de gamepagina op hetzelfde origin staan.

Zet deze tags in de `<head>` van een gamepagina. De titel komt uit `<title>`;
de beschrijving en afbeelding zijn optioneel.

```html
<title>Game title</title>
<meta name="description" content="A short description of the game.">
<meta property="og:description" content="A short description of the game.">
<meta property="og:image" content="https://example.com/path/to/thumbnail.png">
```

Voor afbeeldingen worden ook `name="twitter:image"` en relatieve image-URLs
ondersteund. Als er geen afbeeldingstag is, gebruikt de kaart
`public/game-thumbnail.svg` als standaardafbeelding.

## Bouwen en publiceren

```bash
npm run build
```

Dit controleert eerst de code (`astro check`) en zet daarna de volledige site
in `dist/`. Met `npm run preview` bekijk je die build lokaal.

### Automatisch (GitHub Actions)

Bij elke push naar `main` bouwt de workflow
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) de site en
publiceert die rechtstreeks op GitHub Pages. Daarvoor moet in de
repo-instellingen **Settings → Pages → Source** op **GitHub Actions** staan.

Manueel publiceren zonder te pushen kan via het tabblad **Actions** op GitHub
(*Run workflow*), of met:

```bash
gh workflow run deploy.yml
```
