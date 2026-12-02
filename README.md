# Md Nafeez Fahad — personal academic website

A responsive, static HTML/CSS website prepared for GitHub Pages. No build tools are required.

## Publish with GitHub Pages

1. Create a **public** GitHub repository named exactly `YOUR-GITHUB-USERNAME.github.io`.
2. Upload the contents of this folder to the repository root. Keep `index.html`, `styles.css`, `favicon.svg`, and the `assets/` folder at the top level.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Wait for the deployment to finish. The site will be available at `https://YOUR-GITHUB-USERNAME.github.io`.

## Connect a custom domain

1. In **Settings → Pages → Custom domain**, enter the exact domain you purchased and save.
2. At your domain registrar, add the DNS records GitHub recommends for that domain type. For a `www` subdomain, the CNAME should point to `YOUR-GITHUB-USERNAME.github.io`. For an apex domain such as `example.com`, use the A records shown in the GitHub Pages documentation.
3. Wait for DNS to update, then enable **Enforce HTTPS** in Pages settings when GitHub makes it available.

Keep the GitHub Pages repository public for GitHub Free. The deployed site is public. Do not commit private information or credentials.

## Editing the website

- Edit `index.html` to update profile text and sections.
- Edit `styles.css` to change colors, fonts, spacing, or layout.
- Replace `assets/nafeez-fahad-cv.pdf` to update the downloadable CV. Keep the same filename unless you also change the link in `index.html`.
- Changes pushed to the repository are automatically published.

## Notes

- The site uses Google Fonts when visitors have internet access and falls back to Georgia/Arial if those fonts cannot load.
- Contact links currently use `fahadn@vcu.edu`, based on the supplied CV.
- No custom domain is configured in the files yet because the exact domain name was not included.
