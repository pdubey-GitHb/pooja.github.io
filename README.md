# Acoustic / Water / Intelligence — academic personal website

A responsive, dependency-free academic research website, inspired by the section-based organization of drsianbrooke.com but with its own visual identity around acoustic waves, water, signal processing, and machine learning.

## Preview

Open `index.html` in any modern browser. Internet access is needed only to load the Google Fonts; the site works offline with fallback fonts.

## Publish on GitHub Pages

1. On GitHub, create a **public** repository named `YOUR-USERNAME.github.io` (or any repository name).
2. Upload `index.html` to the repository root and commit it. You can also upload this README.
3. Go to **Settings → Pages → Build and deployment**.
4. Under **Source**, choose **Deploy from a branch**; select branch `main` and folder `/(root)` and click **Save**.
5. Your site will appear at `https://YOUR-USERNAME.github.io/` (for that special repository name), or `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` (for an ordinary repository).
6. GitHub Pages publishing may require a little time after the commit. Check the Pages settings for the resulting URL.

## Before making it public

- The profile is for **Dr. Pooja Dubey**. Confirm other professional details before publishing.
- Replace `YOUR_EMAIL@example.com` with the preferred public contact address.
- Replace the generic Google Scholar and GitHub links with your actual profile URLs.
- Replace the **topic-summary placeholders** under Publications with verified titles, journal citation details and DOI links.
- Add a downloadable `cv.pdf` only when ready and create a link in the hero section.
- Update affiliation / experience information to reflect current appointments.

## Customizations

All website code is in `index.html`. At the start of its `<style>` block, change the CSS variables `--bg`, `--aqua`, and `--blue` to adjust the theme. The animated acoustic-wave graphic is drawn with HTML Canvas inside the inline `<script>` block. The `prefers-reduced-motion` preference is respected. A dark/light toggle is built in.

No build system, API key, tracking script, or paid hosting is required.
