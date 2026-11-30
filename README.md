# Tedu4All.github.io - TEDU4ALL / TEDDY website

A responsive, static HTML/CSS website based on the TEDU4ALL group project presentation.

## Files
- `index.html`: page content and structure
- `styles.css`: responsive styling
- `assets/teddy-mascot.png`: mascot extracted from the presentation
- `assets/campus-map.jpg`: campus map image extracted from the presentation
- `manifest.sh`: recreates the project directory structure and files when run alongside the source package

## Preview locally
Run a local web server from this directory:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish and use with Google Sites

Google Sites does not host a complete multi-file HTML/CSS project as a native site. Recommended workflow:

1. Publish this folder to a static hosting provider, such as GitHub Pages, Cloudflare Pages or Netlify.
2. In Google Sites, choose **Insert > Embed > By URL**.
3. Paste the published website URL.
4. Resize the embed frame to the desired height and publish the Google Site.

You can also use **Insert > Embed > Embed code** for small self-contained HTML snippets, but this project is designed to be hosted as a normal static website so its CSS and image assets load reliably.

## Important content note
The site distinguishes the project concept and proposed capabilities from features that still require implementation and testing. In particular, the navigation example is illustrative, not a live navigation service. Review the privacy section and publish a complete privacy policy before collecting real user data.

## Customization
- Edit text and sections in `index.html`.
- Adjust colors, spacing and responsive behavior in `styles.css`.
- Replace images in `assets/` while keeping the same filenames, or update their paths in `index.html`.
- The Google Fonts import is optional. If external fonts are unavailable, the page falls back to system fonts.
