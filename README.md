# SlideInk website

Official static website for SlideInk.

## Localization architecture

GitHub Pages builds the site with Jekyll. The complete site structure lives in three shared layouts:

- `_layouts/home.html`
- `_layouts/privacy.html`
- `_layouts/support.html`

All translated text is stored in `_data/locales/<language>.json`. Language route files contain front matter only and select a layout and locale. This keeps markup, accessibility and SEO behavior in one maintainable place.

English is served at `/`, `/privacy/` and `/support/`. Other languages use `/<language>/`, `/<language>/privacy/` and `/<language>/support/`.

The small script in `assets/site.js` handles the language selector (it remembers only an explicitly chosen language in local storage) and closes the mobile menu. Page content remains fully rendered HTML and works without JavaScript.

`404.html` (layout `_layouts/not_found.html`) is the page GitHub Pages serves for unknown URLs. `assets/social/slideink-og.png` is the image shown when a page is shared.

The homepage hero video is a real recording of the app in the page language (`assets/video/<language>/`: MP4, WebM and a poster frame with the circled code): the panel slides out over a parcel pickup page and the opacity slider shows the page underneath, a reminder is typed and set for 7 PM with the bell, the pickup code is circled and written down by hand, the reminder card appears over a map and is marked done, and finally the yellow logo stroke and the slogan are written by hand. `assets/hero-demo.js` plays it once when it is on screen and drives the small pause/replay button; visitors who prefer reduced motion see the final frame. Its screen-reader description is `home.hero.video_label` and the handwritten line is in the page as hidden text (`home.hero.video_text`). The English brand slogan (`slogan` in `_config.yml`) is no longer used by the templates.

The site does not use cookies, analytics or trackers.
