# Mason Jar Films Website - Start Here

This is the live working doorway for the Mason Jar Films website project.

## Live Folder

`/Users/jones/Business/Mason Jar/Website 2026/masonjarfilms`

This folder is a git repository. Use this local folder as the source of truth for website file edits.

## Current Stack

- Site type: static HTML/CSS/JS
- Domain: `masonjarfilms.com`
- Registrar: Squarespace, domain only
- Hosting/deployment: Cloudflare Workers/Pages
- GitHub repo: `masonjarfilms/masonjarfilms-site`
- Branch: `main`
- Local deploy flow: edit files locally, commit in GitHub Desktop, push to GitHub, Cloudflare auto-deploys
- Contact form: Formspree endpoint `https://formspree.io/f/mojbwzgl`

## Core Site Files

- `index.html` - home page
- `films.html` - films page
- `about.html` - about page
- `contact.html` - contact page
- `css/main.css` - shared site styles
- `assets/logos/mjf-logo-horizontal.svg` - nav logo
- `assets/logos/mjf-monogram.svg` - footer/monogram
- `assets/video/homepage-loop.mp4` - final homepage hero loop

## Campaign / Upgrade Pages

The `/upgrade/` folder contains 4K campaign pages and comparison pages.

Current confirmed offer strategy as of June 29, 2026:

- `/upgrade/short/` remains open at $299.
- `/upgrade/feature/` remains open at $399.
- `/upgrade/documentary/` remains open at $499.
- The prior Father's Day deadline of June 21, 2026 has passed; post-deadline ordering language is intentional.

Do not mix this website maintenance folder with MJ4K campaign execution work. Treat `/upgrade/` here as live website pages and comparison assets only.

## Shared Brand Context

Use these references across Mason Jar Films work:

- `/Users/jones/Documents/Rebuild from Claude/MASON_JAR_FILMS_OPERATING_STRUCTURE.md`
- `/Users/jones/Documents/Rebuild from Claude/Recovered Projects/Mason Jar Films Website Rebuild/START_HERE.md`
- `/Users/jones/Documents/MJ - 4K Campaign/docs/CPJ_Voice_Style_Guide_v4.md`
- `/Users/jones/Documents/MJ - 4K Campaign/docs/Super8_Upscaling_Workflow.md`

## Claude Recovery Read Order

For website work, read these recovered summaries in this order:

1. `Website - Copy & Structure - COMPLETE`
2. `<ARCHIVED> Building masonjarfilms.com with GitHub and Netlify`
3. `Mason Jar Films website development`
4. `Super 8mm wedding film rebranding in 3 days`

Recovery folder:

`/Users/jones/Documents/Rebuild from Claude/Recovered Projects/Mason Jar Films Website Rebuild`

## Current Known Open Loops

- Add/confirm About page photos:
  - `assets/images/chris-1976.jpg`
  - `assets/images/chris-austin-bw.jpg`
- Add/confirm MediaZilla embeds on `films.html`:
  - hero film
  - Natalie & Jack
- Confirm whether `netlify.toml` exists; if absent, no action needed. If present, treat as legacy.
- Add SOP note if needed: homepage video exports should strip audio tracks when possible.

## How To Work

Use Codex for file edits, comparisons, local previews, and deployment-safe changes.

Use ChatGPT for brand/copy/strategy thinking when no local file edits are needed.

When strategy decisions are made in ChatGPT, bring the final decision back into Codex and save it into this project as a markdown note or code change.

## First Step In A New Website Thread

1. Read this file.
2. Read `MJF_Infrastructure_Reference.md`.
3. Read `MJF_Website_SOP.md`.
4. Check `git status`.
5. Inspect the specific files relevant to the task before editing.
