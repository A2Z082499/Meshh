# Video Editor Portfolio

A fast, single-page portfolio for showcasing video edits. No build step, no dependencies. Just HTML, CSS and a little JavaScript.

**Live site:** `https://YOUR-USERNAME.github.io/YOUR-REPO/`

## Customize it

Open `index.html` and edit the block marked `EDIT THIS SECTION`:

- `PROFILE`: your name, photo (`assets/profile.webp`), availability badge, headline, bio, tools, stats, email and social links.
- `PROJECTS`: one line per video. Set `type` to `youtube`, `vimeo` or `file`, and `id` to the video ID (or a file path for `file`).
- `thumb` (optional): a custom thumbnail image path or URL. YouTube thumbnails load automatically.

### Adding videos

| Type | `id` value | Example |
|------|-----------|---------|
| `youtube` | The ID after `v=` in the URL | `dQw4w9WgXcQ` |
| `vimeo` | The number at the end of the URL | `123456789` |
| `file` | Path to an mp4 in this repo | `videos/spot.mp4` |

For `file` videos, create a `videos/` folder and add your mp4. GitHub limits files to 100 MB, so YouTube or Vimeo is recommended for larger edits.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `portfolio`).
2. Upload `index.html`, the `assets/` folder (your profile photo) and `README.md`, or push them with git.
3. Go to **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
5. After a minute, your site is live at the URL shown on that page.

To use a URL like `https://your-username.github.io`, name the repository `your-username.github.io`.

## Features

- Showreel button and click-to-play project cards
- Category filters
- Light and dark mode that follow the visitor's system setting
- Responsive layout, keyboard accessible, respects reduced-motion settings
