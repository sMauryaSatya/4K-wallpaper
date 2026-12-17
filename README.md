# Cybersewax – HD Wallpapers

A small, dependency-free gallery of five portrait HD phone wallpapers (Hanuman, Narasimha, Rama, Mahindra Scorpio, Royal Enfield). Browse, preview full size, and download each image. Dark, ember-orange and gold look.

## Features
- Responsive grid with category filter (All / Devotional / Rides)
- Full-size lightbox preview with keyboard navigation (← → Esc)
- One-click download
- Light and dark theme (follows system setting)
- Plain HTML/CSS/JS — no build step

## Project structure
```
index.html   # the whole site (HTML, CSS, JS)
images/      # wallpaper JPGs (941×1672 px)
```

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```
Opening `index.html` directly also works, but downloads work best over http.

## Deploy on GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Your site will be live at `https://<username>.github.io/<repo>/`.

## Adding a wallpaper
1. Put the JPG in `images/`.
2. In `index.html`, add an entry to `DATA` (width, height, size in MB, `src`) and to the `W` array (id, title, category, filename, description).

## Notes
Fonts (Hanken Grotesk, Marcellus) load from Google Fonts. Add a `LICENSE` file of your choice and make sure you have rights to all images before publishing.

![image alt](https://github.com/sMauryaSatya/4K-wallpaper/blob/aac7a12482a399a37a189d47033462e0602370f4/Royal-Enfield-Wet-Road-HD.jpg)
