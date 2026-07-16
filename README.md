# Mason Jar Films — Site

This is the live source folder for `masonjarfilms.com`.

Current stack:

- Static HTML/CSS/JS
- GitHub repo: `masonjarfilms/masonjarfilms-site`
- Hosting/deployment: Cloudflare Workers/Pages
- Domain registrar: Squarespace, domain only
- Contact form: Formspree

Every push to `main` deploys through Cloudflare.

## File Structure

```
masonjarfilms/
├── index.html          ← Home
├── films.html          ← Films
├── about.html          ← About
├── contact.html        ← Get in Touch
├── css/
│   └── main.css        ← All styles
├── fonts/
│   ├── Delicious-Roman.woff2
│   ├── Delicious-Bold.woff2
│   ├── Delicious-BoldItalic.woff2
│   └── Delicious-Italic.woff2
└── assets/
    ├── logos/
    │   ├── mjf-logo-horizontal.svg   ← Nav logo (85px tall)
    │   └── mjf-monogram.svg          ← Footer seal (40px)
    ├── images/
    │   ├── chris-1976.jpg            ← About page top image, when added
    │   └── chris-austin-bw.jpg       ← About page bottom image, when added
    └── video/
        └── homepage-loop.mp4         ← Final homepage autoplay clip
```

## Assets to Drop In

### Images (about page)
- `/assets/images/chris-1976.jpg` — color still, top right
- `/assets/images/chris-austin-bw.jpg` — B&W, bottom right
Instructions in `about.html` comments show how to uncomment the `<img>` tags.

### Mediazilla Embeds (films page)
Open `films.html` and replace the embed comments with your Mediazilla iframe code.
When an embed is added, add the class `has-embed` to the parent `.featured-film` 
or `.grid-film` to hide the placeholder play button.

## Current Deploy Flow

1. Edit files in this local folder.
2. Commit changes to `main`.
3. Push to GitHub.
4. Cloudflare auto-deploys the site.

There is no build step.

## Legacy Netlify History

This site briefly started on Netlify before moving to Cloudflare.

Keep this history for troubleshooting only:

- Netlify was previously connected to the site/repo during the initial launch path.
- The live site is now served through Cloudflare, not Netlify.
- The domain remains registered at Squarespace, but Squarespace should only act as the registrar.
- In early June 2026, stale Netlify/Squarespace routing caused confusion after Netlify credits refreshed and Netlify appeared to try to interact with the site again.

If the website starts loading incorrectly again, check for old Netlify or Squarespace settings trying to control `masonjarfilms.com`. The intended live path is:

`Squarespace domain registration → Cloudflare nameservers/DNS → Cloudflare Workers/Pages → GitHub main branch`
