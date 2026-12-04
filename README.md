# Portfolio

A hand-built portfolio site: plain HTML, CSS and a little JavaScript. No build step, no framework. It's ready for GitHub Pages.

## What's here

```
index.html          Home: intro, selected work, experience, contact
about.html          About: photo, bio, how you work, experience, toolkit
work/project-*.html Case studies (one per project, same template)
404.html            Page shown for broken links
css/style.css       All styles. Colours and fonts are variables at the top.
js/main.js          Mobile menu, scroll fade-ins, case-study side menu
assets/             Favicon, images, résumé
.nojekyll           Tells GitHub Pages to serve files as they are
```

## Make it yours

1. **Your details.** Search all files for `Your Name`, `you@example.com`, `yourname`, `Company Name` and `City`, and replace them.
2. **Résumé.** Add your PDF as `assets/resume.pdf`.
3. **Photo.** Add `assets/images/portrait.jpg` (4:5) and swap the placeholder in `about.html` (instructions are in a comment there).
4. **Projects.** In `index.html`, edit the four project cards. Each links to a page in `work/`. To use a real thumbnail, replace `<div class="mock">…</div>` with `<img src="assets/images/thumb.jpg" alt="…">` (4:3 works best).
5. **Case studies.** Each `work/project-*.html` has grey guidance text in every section telling you what to write. Replace it, and swap placeholders for images. The example numbers (−48%, etc.) are placeholders too.
6. **Colours and fonts.** Edit the variables at the top of `css/style.css`. Dark mode follows the visitor's system setting.

**Image tips:** export at 2× the displayed size, use JPG or WebP for screenshots, and keep each file under ~500 KB so pages load fast. Always write `alt` text.

To add a project, copy a card in `index.html`, copy a `work/` page, and update the "Next project" link at the bottom of the case studies.

## Preview on your Mac

Double-click `index.html` to open it in your browser. Or, for a closer match to the live site, run this in the folder and open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Publish on GitHub Pages

1. Create a free account at github.com.
2. Create a new **public** repository named exactly `yourusername.github.io` (your GitHub username). Don't add a README.
3. Upload the files, either way:
   - **In the browser:** on the new repo page click **uploading an existing file**, drag in everything from this folder (including the `css`, `js`, `work` and `assets` folders), then **Commit changes**.
   - **With git:** in this folder run
     ```bash
     git init
     git add .
     git commit -m "First version of portfolio"
     git branch -M main
     git remote add origin https://github.com/yourusername/yourusername.github.io.git
     git push -u origin main
     ```
4. In the repo go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
5. After a minute or two the site is live at `https://yourusername.github.io`.

Every time you push or upload changes, the site updates within a couple of minutes.

## Use your own domain (optional)

1. In **Settings → Pages → Custom domain**, enter your domain (e.g. `yourname.com`) and save. GitHub adds a `CNAME` file to the repo.
2. At your domain registrar, add DNS records:
   - For `yourname.com`: four **A** records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - For `www`: a **CNAME** record pointing to `yourusername.github.io`
3. Back in Pages settings, tick **Enforce HTTPS** once it becomes available (can take up to a day).

Check GitHub's current guide ("Managing a custom domain for your GitHub Pages site") in case these addresses change. If your domain currently points at Framer, switching these records moves it to this site, so do it only when you're ready to retire the Framer version.
