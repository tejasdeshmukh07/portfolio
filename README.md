# Tejas Deshmukh: Cloud & DevOps Portfolio

Static site built with HTML5, CSS3 and vanilla JavaScript. No build step, no frameworks.

## Before you publish
- **Resume:** `assets/Tejas_Deshmukh_Resume.pdf` is a simple version generated from the facts on this site. Replace it with your own resume using the same filename.
- **Project links:** the "Browse my GitHub" buttons open your GitHub profile. Point them at the real repository URLs in `index.html` when you have them.

## Run locally
Open `index.html` in a browser, or serve the folder:
```
cd portfolio
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy on GitHub Pages
1. Create a repository (for example `portfolio`) and push the contents of this folder to the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. After a minute your site is live at `https://tejasdeshmukh07.github.io/portfolio/`.

## Deploy on Netlify
- **Drag and drop:** open app.netlify.com/drop and drop the `portfolio` folder.
- **From Git:** New site → Import from Git → pick the repo. Leave the build command empty and set the publish directory to `.`.

## Deploy on Vercel
- Install the CLI (`npm i -g vercel`), run `vercel` inside the folder, accept the defaults, then `vercel --prod`.
- Or import the Git repository at vercel.com/new with Framework Preset **Other**, and no build command.

## Fonts
Inter and Sora load from Google Fonts. If they are unavailable, the site falls back to system fonts.
