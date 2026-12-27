# spiritrag.github.io

The developer website, served by GitHub Pages at <https://spiritrag.github.io/> from `main` (every push goes live in
a minute or two). Plain HTML and one stylesheet; no build step (`.nojekyll` turns off GitHub's Jekyll pass).

## What's here

| Path                          | What it's for                                                                          |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| `index.html`                  | The home page: a card per game (icon, App Store badge, its page, privacy and support). |
| `espresso-shots/index.html`   | Espresso Shots' own page: header art, a gameplay loop, the screenshots, how it plays.  |
| `espresso-shots/media/`       | That page's pictures and video, made from the game repo's store assets (below).        |
| `espresso-shots/privacy.html` | Espresso Shots' privacy policy: the App Store's Privacy Policy URL, AdMob's GDPR form. |
| `espresso-shots/support.html` | Espresso Shots' support page: the App Store's Support URL.                             |
| `home-page/index.html`        | Home and privacy text for a private app; Google's sign-in setup links to it. Not listed. |
| `app-ads.txt`                 | AdMob's ownership file. One line for the whole AdMob account, so it covers every game. |
| `robots.txt`, `sitemap.xml`   | Everything may be crawled; the sitemap lists every page. Add a new page to it.         |
| `style.css`, `404.html`       | The shared look, and the page for a wrong address.                                     |

## Rules

- **Never move or rename a page that a store listing points to.** The App Store listing, AdMob and the game itself
  link to these URLs. Add new pages instead.
- **`app-ads.txt` stays at the root**, and the App Store listing's website must be this site, or AdMob can't find it.
  `robots.txt` must never block it.
- **Search engines may list every page** (since the launch, 2026-12-01). Only `404.html` and `home-page/` keep
  `<meta name="robots" content="noindex">`. A game that isn't out yet gets `noindex` on its pages until its launch.
- **The App Store badge** is Apple's own, loaded from Apple as its Marketing Tools embed code does
  (toolbox.marketingtools.apple.com → the app → Badges and Lockups); don't redraw or recolour it. Its link carries the
  campaign token `ct=website` (`pt=118932450`), so App Store Connect counts the website's installs.
- **The game page's media** come from the game repo (`SpiritRaG/CoffeeGame`): `header.webp` is
  `docs/store/creative-assets/header-21x9.png` at half size, `share.jpg` its middle at 1200 × 630, `shot-N.webp` the
  store screenshots at half size, `gameplay.mp4` the app preview's first 15 s without sound (590 × 1280, H.264), and
  the icons the app icon. When the store art changes, make them again the same way.
- **When the game changes what it collects** (a new service, new data), update its privacy policy and the date at its
  top, and the App Privacy answers in App Store Connect.

## A new game

Add a folder named after it (`new-game/privacy.html`, `new-game/support.html`, copied from `espresso-shots/` and
rewritten for that game), and list it on `index.html`. `app-ads.txt` needs nothing new if its ads use the same AdMob
account.
