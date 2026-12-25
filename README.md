<div align="center">

<img src="assets/morrow-icon-512.png" alt="Morrow app icon" width="112">

# Morrow

The website for Morrow, a morning routine timer for iPhone.

[Website](https://www.morrow-schedule.com/) · [App Store](https://apps.apple.com/app/id6824169059) · [Support](https://www.morrow-schedule.com/support/) · [Privacy policy](https://www.morrow-schedule.com/privacy/)

<img src="assets/screen-tomorrow.webp" alt="Morrow's Tomorrow screen" width="200"> <img src="assets/screen-running.webp" alt="A morning in progress in Morrow" width="200"> <img src="assets/screen-receipt.webp" alt="The receipt Morrow shows after a morning" width="200"> <img src="assets/screen-insights.webp" alt="Morrow's Insights screen" width="200">

</div>

Tell Morrow when you need to leave or start work, and it sets your alarm from how long your mornings really take. It times each step, and after three finished mornings it plans with your recorded times instead of your guesses.

The app needs iOS 26 or later and a Morrow Plus subscription. This repository holds the website only, not the app's source code.

## The site

Plain HTML and CSS, with no build step.

| Path | Page |
|---|---|
| [`index.html`](index.html) | Home page |
| [`support/`](support/index.html) | Support questions and contact |
| [`privacy/`](privacy/index.html) | Privacy policy |
| [`404.html`](404.html) | Not-found page |
| [`assets/`](assets), [`fonts/`](fonts) | Styles, images and fonts |

To preview it, run this in the repository and open <http://localhost:8000>:

```bash
python3 -m http.server 8000
```

## Contact

Questions about the app go to support@adequatelimited.com.

The fonts, Bricolage Grotesque and Figtree, are under the SIL Open Font License. Their licence texts are in [`fonts/`](fonts).
