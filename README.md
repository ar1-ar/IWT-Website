# Armaan's Portfolio

Personal portfolio website made for the 26CSE0106 (Introduction to Web Technologies) project.

Live site: https://ar1-ar.github.io/IWT-Website/

## What's in this repo

- `index.html` - Home page with a short intro, skills list, and an HTML5 audio clip.
- `projects.html` - Three sample project cards and a table summarizing what I've practiced.
- `contact.html` - Contact form with client-side validation and query-string topic selection (like `contact.html?topic=project`).
- `css/styles.css` - Custom stylesheet loaded after Bootstrap for colors, spacing, hover transitions, and mobile tweaks.
- `assets/` - SVG icons/thumbnails (`favicon.svg`, `avatar.svg`, `project1.svg` to `project3.svg`) and `intro-audio.wav`.

## Built with

- HTML5 (semantic tags, tables, forms, audio)
- CSS3 (external stylesheet, media query for mobile, simple fade-in)
- Bootstrap 5 via CDN (navbar, grid, cards, validation styles)
- Small inline JS snippet on `contact.html` for form validation and reading URL params

## How I put it together

1. Sketched out a 3-page layout (Home, Projects, Contact) sharing the same navbar and footer.
2. Wrote the HTML pages first using Bootstrap's grid and responsive navbar.
3. Added `css/styles.css` on top of Bootstrap to switch to a light off-white and dark green palette and adjust spacing on smaller screens.
4. Set up form validation on the contact page so empty fields or invalid emails show error messages instead of reloading the page.
5. Tested mobile views, keyboard focus, and file loading in Chrome DevTools.
6. Uploaded the files to GitHub and turned on GitHub Pages from the `main` branch.

## Running it locally

Download the repo (or clone it) and open `index.html` in any browser. No backend or build step is needed.
