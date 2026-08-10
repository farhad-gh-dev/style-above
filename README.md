# Style Above

A single-page, fully responsive landing-page template for a creative/design agency.
It's a static site — plain HTML and CSS with a little jQuery — so there's **no build
step and no dependencies to install**.

The page is organized into these sections: a hero header with navbar, a features
("welcome to website") block, a featured-works portfolio grid, a "what we offer"
services grid, a "why choose us" block, an animated stats counter, a pricing table,
team profiles, a recent-news/blog grid, a contact section with a form, and a footer.

## Project structure

```
.
├── index.html      # The entire page — every section lives here
├── style.css       # All custom styles
├── images/         # Photos, logo, and background images used by the page
└── libs/           # Vendored third-party libraries (see below)
```

## Vendored libraries (`libs/`)

All third-party code is committed into `libs/` and loaded with **relative paths** from
`index.html`. There is no CDN dependency and no package manager — the site works fully
offline, exactly as committed.

| Library          | Version | Used for                                  | Path                                   |
| ---------------- | ------- | ----------------------------------------- | -------------------------------------- |
| Bootstrap        | 4.3.1   | Grid, navbar, buttons, responsive layout  | `libs/bootstrap/css`, `libs/bootstrap/js` |
| Font Awesome Free | 5.11.2  | Icons (solid, regular, brands) + webfonts | `libs/fontawesome/`                    |
| jQuery           | 3.4.1   | Required by Bootstrap 4's JS              | `libs/jquery/jquery-3.4.1.min.js`      |
| axe-core         | —       | In-browser accessibility audit (dev aid)  | `libs/axe.min.js`                      |

> **Note:** On load, the page runs an `axe.run()` accessibility audit and logs any
> violations to the browser console. It's a development aid only and doesn't change
> what the user sees. To remove it, delete the `axe.min.js` `<script>` and the inline
> `axe.run()` block near the bottom of `index.html`.

## Running it

Because everything uses relative paths, you can simply **open `index.html` in a
browser** (double-click it, or `File → Open`).

For the most reliable result — and so the Font Awesome webfonts and the axe-core audit
behave the same as in production — serve the folder over a local HTTP server instead of
`file://`:

```bash
# Python 3 (no install needed)
python -m http.server 8000
# then open http://localhost:8000

# or, with Node.js
npx serve .
```

In VS Code you can also use the **Live Server** extension ("Go Live").

## Credits

Original template design by **Mohammad Hosein** (credited in the page footer).
