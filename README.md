# Oliver Garcia: Portfolio

**Live site:** https://oliver-g-dev.github.io/portfolio/

A one-page portfolio for my work in IT and programming. Plain HTML and CSS, no frameworks, responsive from phones to desktops.

## Built with

- HTML5 (semantic elements: `header`, `nav`, `main`, `section`, `footer`)
- CSS3 (Flexbox, Grid, media queries)
- [Archivo](https://fonts.google.com/specimen/Archivo) from Google Fonts
- Git and GitHub Pages

## Files

```
portfolio/
├── index.html    page content
├── style.css     all styling
├── favicon.svg   browser tab icon
├── barcode.svg   decorative barcode
└── README.md     this file
```

## Deployment steps (GitHub Pages)

1. Create a new public repository on GitHub named `portfolio`. Don't add a README; this project already has one.
2. In Terminal, from the project folder, push the code:
   ```bash
   cd ~/Desktop/Portfolio
   git init
   git add .
   git commit -m "Add portfolio site"
   git branch -M main
   git remote add origin https://github.com/Oliver-G-Dev/portfolio.git
   git push -u origin main
   ```
3. On GitHub, open the repository and go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set the branch to **main** and the folder to **/ (root)**, then click **Save**.
6. After a minute or two, the live link appears at the top of the Pages settings: `https://oliver-g-dev.github.io/portfolio/`.

## Updating the site

Every push to `main` redeploys the site automatically:

```bash
git add .
git commit -m "Describe the change"
git push
```

## Preview locally

Open `index.html` in a browser, or run a local server from the project folder:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Notes

- All file paths are relative (`style.css`, not `/style.css`) so they work under the `/portfolio/` address on GitHub Pages.
- File names are lowercase. GitHub Pages treats `Style.css` and `style.css` as different files, even though macOS doesn't.
