# FatMika Games — legal

Public home for FatMika Games app policies, linked from store listings and
served as HTML via GitHub Pages at **https://www.fatmika.com/**.

| App | Privacy policy | Account deletion |
|---|---|---|
| NonoPix (Daily Nonogram) | [page](https://www.fatmika.com/nonopix/privacy/) · [md](nonopix/PRIVACY.md) | [page](https://www.fatmika.com/nonopix/delete-account/) · [md](nonopix/DELETE-ACCOUNT.md) |
| SumDoku (Daily Killer Sudoku) | [page](https://www.fatmika.com/sumdoku/privacy/) · [md](sumdoku/PRIVACY.md) | [page](https://www.fatmika.com/sumdoku/delete-account/) · [md](sumdoku/DELETE-ACCOUNT.md) |
| Plotto (Daily Shikaku Puzzle) | [page](https://www.fatmika.com/plotto/privacy/) · [md](plotto/PRIVACY.md) | [page](https://www.fatmika.com/plotto/delete-account/) · [md](plotto/DELETE-ACCOUNT.md) |
| Sorta Kinda (Cozy Shelf Sort) | [page](https://www.fatmika.com/sortakinda/privacy/) · [md](sortakinda/PRIVACY.md); terms: [page](https://www.fatmika.com/sortakinda/terms/) · [md](sortakinda/TERMS.md) | not needed (no account; progress stays on the device) |
| PixPeel (Arrow Puzzle) | [page](https://www.fatmika.com/pixpeel/privacy/) · [md](pixpeel/PRIVACY.md) | not needed (no account, no data) |
| Canary Camp | [page](https://www.fatmika.com/canary-camp/privacy/) · [md](canary-camp/PRIVACY.md); terms: [page](https://www.fatmika.com/canary-camp/terms/) · [md](canary-camp/TERMS.md) | not needed (no account; anonymous RevenueCat id only) |
| Charmdeck (Solitaire Roguelike) | [page](https://www.fatmika.com/charmdeck/privacy/) · terms: [page](https://www.fatmika.com/charmdeck/terms/) | not needed (no account; anonymous RevenueCat id only) |

The `*/index.html` pages are the store-facing copies; the markdown files are
the editable sources. Update both together.

Questions: **contact@fatmika.com**

Game pages: `<game>/index.html` (NonoPix, SumDoku, Plotto, Charmdeck, Sorta Kinda, PixPeel) share `assets/site.css`; their images are WebP copies of each app's store art in `assets/games/<game>/` (icon 256, feature graphic 1024, screenshots 540 wide).

Search and AI agents: `robots.txt`, `sitemap.xml` and `llms.txt` sit at the root.
Add new pages to `sitemap.xml` and `llms.txt`, and give each game page a
canonical link and a `MobileApplication` JSON-LD block like the existing ones.
When a game reaches the App Store, set its `operatingSystem` to "Android, iOS"
and add the App Store link to its `sameAs` list.
