# Sabbir's Portfolio Website

A simple multi-page personal portfolio website built with plain HTML. The site showcases two beginner web-dev practice projects (a movie ranking page and a birthday invite page) along with About Me and Contact Me pages.

This project also includes `solution.html`, a reference/example version of the same portfolio (used for comparison while learning), and `goal.png`, a screenshot of what the finished site should look like.

## 📁 Project Structure

```
portfolio/
├── index.html              # Main landing page (entry point)
├── solution.html            # Reference solution / example version of index.html
├── goal.png                  # Screenshot of the target finished design
├── assets/
│   └── images/                # Preview images used on the homepage
│       ├── movie ranking project.png
│       └── birthday project.png
└── public/
    ├── movie-ranking.html     # "Movie Ranking" mini project page
    ├── birthday-invite.html   # "Birthday Invite" mini project page
    ├── about.html             # About Me page
    └── contact.html           # Contact Me page
```

> **Note:** The `assets/images` folder referenced by `index.html` was not included in the upload — you'll need to add `movie ranking project.png` and `birthday project.png` to `assets/images/` for the homepage previews to display correctly.

## 📄 Page Descriptions

| File | Description |
|------|-------------|
| `index.html` | Homepage with title, intro, and links/previews to both mini-projects, plus links to About and Contact pages |
| `public/movie-ranking.html` | A short page listing a critic's top 3 favorite movies with short reviews |
| `public/birthday-invite.html` | A birthday invitation with date, image, items to bring, and a Google Maps link to the venue |
| `public/about.html` | Placeholder "About Me" page with filler (Lorem Ipsum) text |
| `public/contact.html` | Simple contact details page (phone, email, address) |
| `solution.html` | Example/reference version of the homepage for comparison |

## 🚀 How to Use

1. Make sure the folder structure above is preserved (especially the `public/` and `assets/images/` paths, since `index.html` links to them using relative paths).
2. Open `index.html` in any web browser — no build tools, server, or dependencies required.
3. Navigate using the links on the homepage to view each sub-page.

## 🛠️ Tech Stack

- **HTML5** only — no CSS or JavaScript is currently used (there's a commented-out `<style>` block in `index.html` left in as a placeholder for future styling).

## 🔧 Known Issues / Improvement Ideas

- `index.html` image paths use a space in the filename (`movie ranking project.png`) — consider renaming to use hyphens (e.g. `movie-ranking.png`) as seen in `solution.html`, to avoid broken links across different systems/servers.
- Missing closing `<head>`/structural tags should be double-checked (`solution.html` has a slightly cleaner structure than `index.html`).
- No CSS styling has been applied yet — the commented-out style block in `index.html` is a good starting point.
- `about.html` currently has placeholder Lorem Ipsum text — replace with real bio content.
- `contact.html` has placeholder contact details — replace with real info.
- Consider adding a shared `<head>` (favicon, meta tags) and a consistent navbar/footer across all pages.

## ✍️ Author

Sabbir
