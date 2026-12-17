# Yu-Chieh (Jay) Chao

This site uses the [HTML edition of Minimal Light](https://github.com/yaoyao-liu/minimal-light/tree/3786d5d480d2cfb1e384ae83bf43752998d78f80/html_source_file). Open `index.html` in a browser to preview it. The fonts, portrait, icons and styles load locally.

## Editing the page

- Edit the profile and its links in the `<header>` in [index.html](index.html).
- Edit the sections within `<main>` in [index.html](index.html). Uncomment the News section when you have an announcement.
- The publication list is a snapshot of [Google Scholar](https://scholar.google.com/citations?user=rNe-sF8AAAAJ&hl=en&sortby=pubdate) on December 17, 2026. To add a paper, duplicate an entry in the appropriate year group. Keep the newest entries first and update the title, byline, venue, links and link labels.
- Adjust the circle diameter, zoom and framing using the four `--portrait-` variables in [profile.css](assets/css/profile.css). The same framing works on phones.
- The sun and moon button switches between dark blue and white. The default is set by `data-theme="dark"` on the opening tag in [index.html](index.html). Each visitor’s browser saves their choice under `jaychao-theme` when local storage is available.
- Save your changes and refresh the browser.

## Before publishing

The GitHub Pages repository is `JayChao0331/JayChao0331.github.io`. Review the content before publishing. The browser frames the portrait with CSS, so publishing the current assets will make the entire image in `assets/img/portrait.png` available. Edits on your Mac stay local until you push them to GitHub.

## Credits

The template comes from [Yaoyao Liu’s Minimal Light](https://github.com/yaoyao-liu/minimal-light). Its [CC0 dedication](assets/minimal-light-license.txt) covers the upstream template only. Crimson Pro and Ubuntu Mono are bundled with their respective licenses in [assets/fonts](assets/fonts). The Google Scholar icon is outlined from [Academicons](https://jpswalsh.github.io/academicons/) under the SIL Open Font License. The email, LinkedIn and X icons come from [Font Awesome Free](https://fontawesome.com/license/free) by Fonticons, Inc., under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The icons have been scaled and recolored.
