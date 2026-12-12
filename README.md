# Gotham Files

Gotham Files is a web design portfolio about four Batman-themed course projects.
Each case study describes what the original site does and preserves the author's
reflection on building it. The portfolio is static HTML, one shared stylesheet,
an original SVG illustration, and verification screenshots. No build step or
client-side JavaScript is required.

## Pages

| Page | Purpose |
| --- | --- |
| [Home](./index.html) | Introduces the portfolio and indexes the four projects. |
| [Batman History](./landing-page.html) | Explains the history landing page. |
| [Batman Decades](./media-site.html) | Explains the media comparison and the lesson about embedded video. |
| [Gotham Gear](./retail-storefront.html) | Explains the fictional shop, its product pages, and its original artwork. |
| [Gotham Tiles](./css-game.html) | Explains how a Mahjong solitaire game works without JavaScript. |
| [Design notes](./design-notes.html) | Explains the layout, palette, and interaction choices. |
| [Verification log](./verification-log.html) | Records the project details, how it was built, test findings, and evidence for all seven pages. |

## Preview and publish

1. Extract the archive and open `index.html` in a browser to preview the site.
2. To publish, create a GitHub repository and add the extracted files to its
   root, including `.nojekyll` and the `screenshots` directory. Commit them to
   `main` and push if working locally.
3. In the repository, open **Settings > Pages**, choose **Deploy from a
   branch**, then select **main** and **/ (root)**. Save and open the URL
   GitHub shows after deployment.

Links to pages, the stylesheet, and screenshots are relative so they work
under a GitHub Pages repository path as well as in a local preview.

## Accessibility and verification

The site targets WCAG 2.2 AA. Its visual design adapts the dark panels, yellow
accent, and blue focus outline of [Gotham Tiles][tiles] without copying its
stylesheet or images. Semantic landmarks, a skip link, visible focus, and
consistent navigation keep the experience usable without scripting.

The [verification log](./verification-log.html) documents the local test scope
and screenshot evidence. After a change, check all seven HTML pages with the
[W3C Nu Html Checker][nu] and scan them in a browser with axe DevTools or
[axe-core][axe], including WCAG 2.2 A/AA rules. Tab through each page, activate
the skip link, and check reflow at 320 CSS pixels. Refresh the verification
evidence if the pages change. A clean tool scan alone is not a full WCAG audit.

[tiles]: https://crazyfunelephant-del.github.io/Gotham-Tiles/
[nu]: https://validator.w3.org/nu/
[axe]: https://github.com/dequelabs/axe-core
