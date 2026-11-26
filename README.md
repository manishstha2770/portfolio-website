# Manish Shrestha Portfolio

A static, responsive portfolio website for Manish Shrestha. The complete website source, portrait image, and optional Docker setup are saved in this folder. It does not need a backend, a package manager, or third-party JavaScript libraries.

## Project files

```text
manishshrestha-portfolio/
├── Dockerfile              # Optional Nginx container setup
├── README.md               # This project and source-code guide
└── site/
    ├── index.html          # All page content, CSS styles, and JavaScript
    └── portfolio.jpeg      # Portrait used in the homepage hero
```

## How the website is built

The whole page is in [`site/index.html`](site/index.html):

- **HTML** provides the page content, navigation, headings, cards, links, and footer.
- **CSS** is inside the page's `<style>` element. It controls the dark color palette, layout, typography, cards, buttons, portrait frame, and mobile layouts.
- **JavaScript** is a short inline script at the end of the page. It fills in the current year in the footer.

The portrait is a separate image file at `site/portfolio.jpeg`; the page loads it with a relative path. Keep the image in the same folder as `index.html`, or update the image's `src` attribute if you move it.

## Website sections

The top navigation links to sections on the same page:

1. **Home / hero** — Name, professional introduction, location, calls to action, and portrait.
2. **About** — Background and cybersecurity focus areas.
3. **Skills** — Cards describing security operations, Azure, AWS, AI and automation, identity security, and tools.
4. **Certifications** — A roadmap of Microsoft and AWS credentials.
5. **Projects** — Project and research descriptions with related technology tags.
6. **Education** — Webster University education information.
7. **Contact** — GitHub and LinkedIn links.
8. **Footer** — Copyright text with an automatically updated year and a back-to-top link.

## Design and behavior

- The CSS custom properties near the top of the `<style>` element define the main background, surface, accent, text, and border colors.
- The main content uses responsive grid and flexbox layouts. At narrower screen widths, the hero and About layouts stack, and the card grid changes from three columns to two and then one.
- The navigation and buttons link to page sections using HTML fragment links such as `href="#projects"`.
- The page includes a reduced-motion preference so people who request less motion do not get smooth scrolling or hover transitions.
- There are no external font, CSS, or JavaScript dependencies.

## View it locally

The simplest option is to open `site/index.html` in a browser. Alternatively, start Python's built-in static web server from this folder:

```sh
python3 -m http.server 8000 --directory site
```

Then open <http://localhost:8000/>. Stop the server with `Ctrl+C`.

## Run it with Docker

The Dockerfile copies the contents of `site/` into an Nginx web server. From this folder, build and run it with Docker Desktop running:

```sh
docker build -t manishshrestha-portfolio:local .
docker run --rm -d --name manish-portfolio-local -p 127.0.0.1:8083:80 manishshrestha-portfolio:local
```

Open <http://127.0.0.1:8083/>. To stop the container:

```sh
docker stop manish-portfolio-local
```

If port `8083` is already in use, replace `8083` in the `docker run` command and browser address with another available port.

## Customize the portfolio

1. Open `site/index.html` in a text or code editor.
2. Edit the text inside the relevant HTML section. The navigation labels and section IDs should stay aligned so the page links continue to work.
3. Replace `site/portfolio.jpeg` to use a different portrait, keeping the same filename, or update the image `src` path in the hero section.
4. Replace the LinkedIn URL (`https://www.linkedin.com/`) with the correct personal profile URL.
5. Update certification names and statuses to reflect earned credentials accurately; the current cards say **Status to confirm**.
6. Add project repository links when the project implementations are available.
7. Refresh the browser to see the changes. No build step is required.

## Publish it

This is a static website: a static hosting service can publish the `site/` directory directly. The Docker option serves the same static files through Nginx.
