# Budget - Spending Tracker

The static product, support and legal website for Budget, published by MEDET TLEUGABYLULY LIMITED.

- Website: [tsx.nz/budget-legal](https://tsx.nz/budget-legal/)
- App Store: [Budget - Spending Tracker](https://apps.apple.com/us/app/budget-spending-tracker/id6479639999)
- Support: [nzmedet@gmail.com](mailto:nzmedet@gmail.com)

## Pages

- `index.html` — product overview and app screenshots.
- `faq.html` — accessible, expandable help topics.
- `support.html` — support contact and issue-reporting guidance.
- `changelog.html` — version notes and the last confirmed release status.
- `privacy.html` — Privacy Policy.
- `terms.html` — Terms of Use.
- `style.css` — shared responsive styles.

The site uses plain HTML and CSS. No build step or account is required to read its pages. Navigation uses relative links so the site works under the `/budget-legal/` path.

## Preview locally

From the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/). Check the landing page, FAQ, support and legal links at desktop and mobile widths before publishing.

## Publish

GitHub Pages publishes this repository from the root of `main`. Merge or push the reviewed static files to `main`, then verify the GitHub Pages deployment and live links. The legacy [GitHub Pages address](https://nzmedet.github.io/budget-legal/) should continue to reach the site.

## Release wording

The website currently previews version **1.5.0, build 13**, submitted to App Review on **4 December 2026**. The last confirmed status was **Waiting for Review**. Do not change the preview wording to “available” until public release has been verified.

The app repository’s `store.config.json` and `docs/release-1.5.0.md` are the source of truth for feature descriptions, screenshot selection and submission status. Keep the FAQ, support notice and changelog consistent when the release status changes. Screenshots contain synthetic example data.

© 2026 MEDET TLEUGABYLULY LIMITED. All rights reserved.
