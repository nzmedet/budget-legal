# Budget - Spending Tracker

The static product, support and legal website for Budget, published by MEDET TLEUGABYLULY LIMITED.

- Website: [tsx.nz/budget-legal](https://tsx.nz/budget-legal/)
- App Store: [Budget - Spending Tracker](https://apps.apple.com/us/app/budget-spending-tracker/id6479639999)
- Support: [nzmedet@gmail.com](mailto:nzmedet@gmail.com)

## Pages

- `index.html` — product overview and app screenshots.
- `faq.html` — accessible, expandable help topics.
- `support.html` — support email, feature requests and bug reports.
- `changelog.html` — version notes and the last confirmed release status.
- `privacy.html` — Privacy Policy.
- `terms.html` — Terms of Use.
- `style.css` — shared responsive styles.

The site uses plain HTML and CSS. No build step or account is required to read its pages. Navigation uses relative links so the site works under the `/budget-legal/` path.

## Preview locally

Run this command from the repository root.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/). Check the landing page, FAQ, support and legal links at desktop and mobile widths before publishing.

## Publish

GitHub Pages publishes this repository from the root of `main`. Merge or push the reviewed static files to `main`, then verify the GitHub Pages deployment and live links. The legacy [GitHub Pages address](https://nzmedet.github.io/budget-legal/) should continue to reach the site.

## Release wording

Budget **1.6.0** is a preview awaiting App Store review. Version **1.5.0** is the last confirmed public release. Once 1.6.0 is available on the public App Store, update the preview wording on all six pages, including the document metadata, and this file. Preserve the earlier release notes.

The app repository contains the release record in `docs/release-1.6.0.md` and `docs/release-1.6.0-review-confirmation.json`. Use `docs/shortcuts-and-bills.md`, `docs/apple-extensions.md` and `store.config.json` to check feature descriptions and system requirements.

## Screenshots

The images in `screenshots/v1.6/` use synthetic expenses from the app repository’s `screenshots/release/1.6.0/` folder. The Shortcuts example uses the approved two-panel App Store image. Other images are original simulator captures, including the Watch amount keypad and the recurring expense form. Keep older screenshot URLs working for existing links. Check the new image dimensions, alt text and example amounts together.

© 2026 MEDET TLEUGABYLULY LIMITED. All rights reserved.
