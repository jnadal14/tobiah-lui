# Tobiah Lui — Director &amp; Commercial Photographer

A modern, cinematic single-page portfolio for **Tobiah Lui**, a Vancouver-based director and commercial photographer specializing in story-driven films and photography for brands like American Express, Ford Canada, Polestar, and Fairmont Hotels.

Built as a static site — pure HTML, CSS, and vanilla JavaScript — so it runs anywhere and is ready for **GitHub Pages**.

## Features

- **Cinematic hero** — auto-crossfading full-screen showcase of his most eye-catching frames
- **Collaborations marquee** — scrolling list of brand partners (American Express featured)
- **Selected Films** — lazy-loaded Vimeo embeds (click-to-play facades for fast first paint)
- **Photography gallery** — responsive masonry grid with a keyboard-navigable lightbox
- **About + Contact** — bio, stats, gear list, and direct inquiry links
- Fully responsive, accessible, and `prefers-reduced-motion` aware

## Project structure

```
TOBIAH/
├── index.html              # The entire site (markup + styles + scripts)
├── gallery-manifest.js     # Photo order — edit this to add/reorder gallery images
├── assets/
│   ├── images/
│   │   ├── hero/           # Full-screen hero backgrounds
│   │   ├── gallery/        # Masonry photography grid
│   │   ├── work/           # Film posters
│   │   └── about/          # Portraits
│   └── videos/             # (reserved for self-hosted clips)
├── CNAME                   # Custom domain (www.tobiahlui.com)
├── README.md
└── LICENSE
```

## Editing the photo gallery

Drop new photos in `assets/images/gallery/` using URL-safe names (kebab-case, no spaces),
then add a line in **`gallery-manifest.js`** where you want it to appear:

```js
{ src: 'assets/images/gallery/my-new-shot.jpg', alt: 'Short description' },
```

Reorder simply by moving lines. The grid fills top-to-bottom across columns.

## Updating films

Films are Vimeo embeds. To swap one, edit the matching `.film` block in `index.html`
and change the `data-vimeo` ID and `data-poster` image.

## Local development

No build step required:

```bash
# from the project root
python3 -m http.server 1234
# then open http://localhost:1234
```

## Deploying to GitHub Pages

1. Create a new repository (e.g. `tobiah-lui`) and push these files to `main`.
2. In **Settings → Pages**, set the source to `main` / root.
3. The included `CNAME` points the site at **www.tobiahlui.com** — once Tobiah's DNS
   is updated to GitHub Pages, the site goes live on his domain.

## Contact

- **Email**: tobiah@tobiahlui.com
- **Instagram**: [@tobiahlui](https://www.instagram.com/tobiahlui)
- **Location**: Vancouver, British Columbia

---

*© Tobiah Lui Media — All Rights Reserved.*
