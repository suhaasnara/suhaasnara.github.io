# Suhaas Narayanan

Source for https://suhaasnarayanan.com

Plain HTML and CSS, served by GitHub Pages from the `main` branch. Pushing to `main` deploys in about a minute.
The chess section at `/chess/` is a separate repository, [suhaasnara/chess](https://github.com/suhaasnara/chess).

## Layout

- `index.html`: home page
- `experience/`, `projects/` and one folder per project page (`maze`, `premier-league`, `katrina`, `chess-ratings`)
- `assets/site.css`: all styles; `assets/nav.js`: menu; `assets/charts.js`: the charts on the project pages
- `Suhaas_Narayanan_Resume.pdf`: the resume the site links to
- `sitemap.xml`, `robots.txt`, `404.html`, `CNAME`
- `CoachSuhaas.github.io/`: a redirect page kept for the chess site's old address

## Making changes

- **Styles.** Every page loads `/assets/site.css?v=N`. After editing the stylesheet, raise `N` on every page so
  browsers fetch the new copy.
- **Resume.** Replace `Suhaas_Narayanan_Resume.pdf` and keep the file name. The web copy leaves out the phone
  number.
- **Thumbnail charts** (home page cards and the Projects page) are hand-drawn SVGs. They are scaled-down pictures,
  so they carry fewer labels than the full charts, and the label sizes are set per screen width at the end of
  `assets/site.css`. Wide pictures (viewBox 520 across) carry the class `pj-w`. After changing one, check it at
  phone (375 px), tablet (700 px) and desktop widths.
- **Rating sparkline.** Drawn in the page from `/chess/data/uscf-history.json`, which the chess repository updates
  daily.
- **Project numbers.** The Maze page follows the original report; where the report's own figures disagreed, the
  page keeps the ones the charts support.

## Previewing locally

The chess section lives at `/chess/`, so to see both together, make a folder that links to this repository's files
plus a `chess` link to a checkout of the chess repository, and serve it:

    python3 -m http.server 8000 --bind 127.0.0.1

## Domain and mail

DNS is at Cloudflare. HTTPS is enforced for both repositories. Mail to the domain is forwarded by Cloudflare Email
Routing; the domain has SPF, DKIM and a DMARC record (monitoring only, `p=none`).
