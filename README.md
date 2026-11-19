# Aimar Ugarte’s portfolio

A personal site for Aimar Ugarte, an iOS engineer. Built with Astro.

## Local development

Use Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Run `npm run build` to generate the static site in `dist/`. Run `npm run preview` to inspect that build locally.

## Site content and brand

- Edit app contributions, project descriptions, repository links, and experience in `src/data/content.ts`.
- `/links` (`src/pages/links.astro`) is a link-in-bio page. It lists every project with a repository link from `content.ts`, plus the portfolio, GitHub, LinkedIn and email.
- Keep project screenshots in `public/` and provide descriptive alt text.
- The mark is a lowercase “a” in Bricolage Grotesque ExtraBold over the wave, on an ink/paper tile. `public/favicon.svg` (switches with the system theme) and `public/favicon.ico` use heavier cuts for 16–32 px. `public/apple-touch-icon.png` is for iOS home screens, `public/icon-*.png` and `public/site.webmanifest` for Android, and `public/social-preview.png` is the image shown in link previews.
- Fonts are self-hosted in `public/fonts/` (Geist, Geist Mono, and a Bricolage Grotesque subset with only the hero's letters, A I M R U G T E), so pages make no third-party requests. All are under the SIL Open Font License; the license files sit next to them. If the hero name ever uses new letters, regenerate the Bricolage subset.
- `brand/` holds the source logo files (marks, lockup, social preview SVG, a 1024 px avatar), with all letters converted to outlines.

## Publishing

The production address is [augarte.github.io](https://augarte.github.io/). GitHub Actions builds pull requests targeting `main` and deploys pushes to `main` to GitHub Pages.

On GitHub Free, this repository must be public to serve the portfolio at that address.

## License

The site source code is available under the [MIT License](LICENSE). Portfolio copy, screenshots, and branding are excluded from that license. Third-party assets retain their respective licenses.
