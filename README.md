# FreshAccess Capstone project website

Static landing page for the UC Berkeley MIDS (DATASCI 210) FreshAccess Capstone.

- **Live demo (MVP):** https://we-2de287f3f06547ba8ccbeb857c38397c.ecs.us-east-1.on.aws/
- The product source repo is private and is not linked from this site.

## Local preview

Open `index.html` in a browser.

## Video demos

The `#demo` section of `index.html` has three expandable cards: Introduction, Sample user demo, and Denial letter demo. To add a video, put `href="<video link>"` on that card's `<a class="video-placeholder">`. The card says "Video coming soon" until the link is there.

## GitHub Pages

1. Push this repo to GitHub (`mroyal29/freshaccess-website`).
2. **Settings → Pages → Build and deployment**
3. Source: **Deploy from a branch**
4. Branch: `main` / folder: `/ (root)`
5. Site URL will be `https://mroyal29.github.io/freshaccess-website/`

No build step: `index.html`, `styles.css`, and `assets/` are the site.
