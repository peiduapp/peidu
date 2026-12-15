# Peidu website

The public website for Peidu, the iPhone app that reads Chinese text through the camera and shows
pinyin under each character and English below. Served by GitHub Pages at https://peidu.app/.

Plain HTML and CSS, no build step. Edit a file, merge to `main`, and GitHub Pages publishes it
within a minute or two.

## Files

| File | What it is |
| :--- | :--- |
| `index.html` | Home page: hero, feature blocks, privacy, Premium |
| `support.html` | Help page. App Store Connect links to this path, so it must not move |
| `privacy.html` | Privacy policy. App Store Connect links to this path, so it must not move |
| `about.html` | Why Peidu exists, how it works on-device, credits |
| `assets/site.css` | Shared styles, including light and dark mode |
| `assets/img/` | Screenshots, app icon, and Apple's App Store badge |
| `CLAUDE.md` | Rules for anyone (or any AI assistant) editing this repo |

## Common changes

**The App Store link.** The badge on the home page links to https://apps.apple.com/app/id6846131900, and every page's
`apple-itunes-app` line shows Safari's banner for the app. Keep both on any new page.

**Change the Premium price.** Nothing to do here: the site shows no price on purpose. Change it in
App Store Connect.

**Add or replace a screenshot.** Originals live in the app repo under `marketing/`. Shrink to
720 pixels wide, save as WebP, and put the file in `assets/img/`.

## Contact

hello@peidu.app
