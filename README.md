# Rafsan Alam — Portfolio

My personal portfolio website: a warm, dark, single-page site with Home, Projects, Blog and Contact tabs.

## Features
- Tabbed pages (Home, Projects, Blog, Contact) with no page reloads
- "Packet on a wire" scroll progress bar on the left
- An animated server-rack scene above the footer: the packet travels to `web-01`, the terminal answers `200 OK`, then it continues through the gateway to `db-01`
- Line-art drawing of the IICT building at SUST in the background
- Responsive layout for phones, tablets and desktops; respects reduced-motion settings
- Plain HTML, CSS and JavaScript — no build step or dependencies

## Editing content
All text lives in the `SITE` object near the bottom of `index.html`: bio, projects, skills, interests, blog posts and links.
To add a blog post, add an entry to `posts`:

```js
{ title: "Post title", summary: "One-line summary.", date: "2026-12-20", url: "https://..." }
```

## Run it locally
Open `index.html` in any web browser.

## Files
- `index.html` — page content, styles and scripts
- `images/rafsan.jpg` — profile photo
- `images/iict-campus.svg` — IICT building line art

## Contact
- Email: rafsanalam09@gmail.com
- GitHub: [rafsan0079](https://github.com/rafsan0079)
- LinkedIn: [Rafsan Alam](https://www.linkedin.com/in/rafsan-alam-4b5428221/)
