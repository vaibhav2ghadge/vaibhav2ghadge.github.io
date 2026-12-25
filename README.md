# vaibhav2ghadge.github.io

Personal site of Vaibhav Ghadge — plain HTML, CSS and JavaScript with a terminal / developer theme, served with GitHub Pages.

Live at: https://vaibhav2ghadge.github.io/

## Structure

- `index.html` — home page (intro, about, latest posts, contact)
- `blog/index.html` — list of all posts
- `blog/<slug>.html` — individual posts
- `styles.css` — styling
- `script.js` — footer year
- `assets/` — portrait and favicon
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Adding a post

1. Copy `blog/hello-world.html` to `blog/<slug>.html` and edit the title, date and content.
2. Add an entry to the list in `blog/index.html` and to the latest-posts list in `index.html`.
3. Commit and push to `main`; GitHub Pages redeploys automatically.
