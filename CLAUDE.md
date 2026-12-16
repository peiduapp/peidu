# Peidu website

This repo is the public website for the Peidu iPhone and iPad app, served by GitHub Pages at
https://peidu.app/ (the custom domain is set by the `CNAME` file; DNS is at Cloudflare).
It stays public and separate from the private app repo `peiduapp/peidu-ios`.

## Rules

- **Never commit to `main` directly.** Work on a branch and open a pull request for the owner
  to merge.
- **Plain static HTML and CSS, no build step, no JavaScript.** Pages must work as plain files.
- **No analytics, trackers, third-party scripts, or external fonts.** The site makes the same
  promise the app does: nothing is collected. Images and styles are served from this repo.
- **These two pages must keep their addresses**, because App Store Connect will point at them:
  `https://peidu.app/privacy.html` and `https://peidu.app/support.html`. Do not rename or move
  them, and do not delete the `CNAME` file.
- **The name.** Peidu, said "pay-doo". In Chinese, 陪读 (Simplified) or 陪讀 (Traditional). Where
  the Chinese name appears, pair it with what the app does rather than using 陪读 alone.
- **Keep light and dark mode.** Accent colour is `#4651B0` in light mode and `#A2ABF2` in dark
  mode, matching the app. Shared styles live in `assets/site.css`.
- **Positioning.** Lead with "You can speak it. Now you can read it." (the owner's choice,
  2026-12-15; "Read the Chinese you already know." and "Read the Chinese you grew up hearing." were
  tried and dropped). Peidu was made for people who grew up hearing Chinese at home and understand more
  than they can read, often second-generation Chinese Americans; the moments to show are a kid's
  Chinese school homework, and a menu when you want to order in Chinese. The pinyin sits under
  each character, never "above" or "over" it. Say once, gently, that it works for other learners
  too. Do not frame it as a learn-Mandarin app or a traveller app. No lessons, flashcards,
  streaks, or tutors.
- **Keep the privacy page wording stable.** It is the text App Store Connect links to. Restyle
  freely, but change the words only when the owner asks, and update the "Last updated" date
  when you do.
- **Do not put the owner's name on the site,** and do not say who makes it.
- **Credits must stay on the About page:** CC-CEDICT (CC BY-SA 4.0), PaddleOCR (Apache 2.0),
  ONNX Runtime (MIT), and the 字嗨注音標楷 font by But Ko (CC BY 4.0).
- **Screenshots and the app icon come from the app repo** (`peiduapp/peidu-ios`, under
  `marketing/raw/`, `marketing/design/`, and the Xcode asset catalog). Copy and shrink them into
  `assets/img/`; do not edit the originals here. Keep each image under about 100 KB.
- **The App Store badge** in `assets/img/app-store-badge.svg` is Apple's official artwork. Do not
  redraw or recolour it.

## Things that change over time

- **Launched.** The hero button in `index.html` is Apple's App Store badge, linking to
  https://apps.apple.com/app/id6846131900. Every page carries `<meta name="apple-itunes-app" content="app-id=6846131900">`,
  which makes Safari on iPhone and iPad show a banner that opens Peidu in the App Store; keep it
  on any new page.
- **No price on the site.** Premium is described as a one-time unlock with no subscription. The
  App Store shows the price, so a price change never makes the site wrong. Do not add a number.
- **Free allowances.** 10 free Closer Looks, 10 free saves, and one free book of up
  to 5 pages are mentioned on the home page and the Help page.

## Writing

- **The owner's voice rules apply** (kept outside this repo; the main points): no em or en
  dashes, plain words over puffed-up ones, no "It's not X, it's Y", no forced groups of three,
  contractions are fine.
- **Say privacy once and price once.** Privacy lives in the home page's privacy card and the
  Privacy page; "one-time purchase" lives on the Premium card. Don't repeat either in headlines,
  hero lists, Help answers, or the About page.
- **Call it a book,** as the app's screens do (Start book, Book, Play book). Not "Reader mode".
- **No bare email address as a section.** Point to Send Feedback in the app first, with the
  address as the second way; the footer says "Contact".

- **Short.** A headline, one line, and at most two bullets per feature; Help answers in one or
  two lines. Show with an example or a screenshot instead of explaining. Say each thing once.
- **No lone words.** Headings break between sentences, never inside one; the hero headline is
  one sentence per line at every width. Check phone (320–430px) and desktop (1024–1440px).

## Working with the owner

The owner is not a programmer. Explain changes in plain language, give one recommendation rather
than a menu of options, and say exactly which file and which words changed.
