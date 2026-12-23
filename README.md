# snackbraingames.com

Static website of Snackbrain Games, served by GitHub Pages on the custom domain snackbraingames.com.

- `index.html`: studio home page with all games (Arrowtopia, Donut Spin, Paws Apart, Sandly, Trade Trails, Heraldom), English and Polish, switch in the top bar.
- `assets/`: game icons and screenshots; each game card uses its own game's colours and pictures, the studio frame stays plain.
- `privacy.html`: privacy policy for the games (Arrowtopia, Donut Spin, Paws Apart, Sandly, Trade Trails, Heraldom; Android and iPhone) and the website (English and Polish). Add each new game to the list in section 2 before it goes live. URL for Google Play: https://snackbraingames.com/privacy.html
- `app-ads.txt`: AdMob publisher line; add the Unity Ads lines from the Unity dashboard (Organization Settings, App-ads.txt) before Unity serves ads.
- `ads.json`: ad network switch read by the games at start (Heraldom first): `games.<game>.order`, values `admob` and `unity`, first one serves, second is the fallback. Change takes effect at the next app start, no game update.
- `CNAME`: custom domain for GitHub Pages.
- No cookies, no analytics, no third-party scripts. Font Barlow (SIL Open Font License) is self-hosted in `fonts/`.
- `<game>.html`: one page per game (snackbraingames.com/sandly and so on): self-hosted gameplay film (`assets/film/`, 720p H.264), text, screenshots (`assets/shots/`), Google Play button.
- `press.html`: press kit; packages in `assets/press/`.
- `play.html`: links page for social profiles; `?from=youtube` sets the source in the store link (utm_source), nothing is stored.
- When `assets/site.css` or a picture changes under the same name, raise its `?v=` in the HTML files, or returning visitors see the old one from cache.
