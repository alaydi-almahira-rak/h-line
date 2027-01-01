# H-Line Oy — website

Static one-page site for **H-Line Oy / Beauty H-Line**, Turuntie 4, 24100 Salo, Finland.
Finnish is the primary language (`/`), English is the second (`/en/`).

Hand-built HTML, CSS and a small JS file. No frameworks, no build step, no external
requests except the OpenStreetMap embed on the contact section. No analytics, no cookies,
no tracking. Fonts are self-hosted (Cormorant Garamond + Inter, SIL Open Font License).

## Structure

```
index.html            Finnish page (site root)
en/index.html         English page
assets/style.css      all styles
assets/app.js         sticky header, mobile menu, reveal-on-scroll, footer year
assets/fonts/*.woff2  self-hosted webfonts
assets/img/*.jpg      photography (Pexels licence)
```

## Publishing (GitHub Pages)

The site is served by GitHub Pages from this repository:

- Repository: `alaydi-almahira-rak/h-line`
- Branch: `main`, folder `/` (root)
- Live URL: https://alaydi-almahira-rak.github.io/h-line/

To publish a change, edit or add the files in the repository root and commit to `main`.
GitHub Pages rebuilds within a minute or two.

## Google Search Console verification

Two ways, both work without touching the design:

1. **Verification file (easiest).** Add the file Google gives you (for example
   `google1a2b3c4d5e6f7g8h.html`) to the **repository root**, next to `index.html`,
   and commit. It is then live at
   `https://alaydi-almahira-rak.github.io/h-line/google1a2b3c4d5e6f7g8h.html`.
   Nothing else has to change.
2. **Meta tag.** In `index.html` (and `en/index.html` if you want it there too), find the
   commented block near the top of `<head>` labelled
   `GOOGLE SEARCH CONSOLE — META-VAHVISTUS` and replace
   `<meta name="google-site-verification" content="LISÄÄ_TOKEN_TÄHÄN" />` with the tag
   Google gives you, removing the comment marks around it.

The same applies to any other verification file (Bing, Pinterest, etc.): drop it in the
root and commit.

## Placeholders to fill in (contact section)

These are deliberately left empty and marked in the page with a dashed underline:

- phone number
- email address
- opening hours
- booking link (if the salon has an online calendar)

Everything else on the page comes from the PRH trade-register extract (Y-tunnus 0861860-6):
name, address, founding date, name history, auxiliary name, line of business, managing
director.

## Editing text

All copy is in `index.html` (Finnish) and `en/index.html` (English). Sections are labelled
with HTML comments (`<!-- SERVICES -->`, `<!-- ABOUT -->`, …) so they are easy to find.

## Photography

Pexels, free to use under the Pexels licence (no attribution required; credited in the
footer anyway). Photo IDs: 7750124, 28863315, 35225425, 7446667, 3736398, 10317439,
3736523, 3993463. Replace `assets/img/*.jpg` with the salon's own photos when available —
keep the same file names and the page picks them up.
