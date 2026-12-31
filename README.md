# kwelchvisuals.com — live website source

This repository is the **single source of truth** for the public site at
https://kwelchvisuals.com

## How it works
- Hosting: **Netlify** (project "kwelchvisuals.com"), connected to this repo.
- **Every push to `main` auto-deploys** to the live site. No manual uploads.
- `index.html` is the entire site (self-contained, black/gold brand).
- Domain DNS: GoDaddy, apex A record `@ -> 75.2.60.5` (Netlify). 
- Email: Google Workspace (MX records). **Do not change MX/TXT email records.**

## To update the site
Edit `index.html`, commit, and push to `main`. It goes live in ~1-2 min.
(Or just ask Claude to "update the site".)

## If a change breaks the site (rollback)
Netlify keeps every past deploy:
Netlify > project kwelchvisuals.com > **Deploys** > pick a known-good deploy >
**Publish deploy**. The live site reverts instantly. Nothing is lost.

## Backups of the source
- This repo (GitHub) is the primary copy.
- Netlify also stores every historical deploy.
