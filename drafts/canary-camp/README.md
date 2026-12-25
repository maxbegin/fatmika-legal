# Canary Camp launch: prepared, not switched on

**Do not merge this folder.** GitHub Pages serves every file of `main`. The pages here carry `noindex` but would still be open to anybody.
Texts wait for the owner's yes. Models: A free with gems, B a fixed price, C free to start with one purchase (maxbegin/canary#533, not decided).

What is outside this folder on this branch (privacy page, `PRIVACY.md`, game page, `sitemap.xml`) is right for the game that sells nothing, and can go live by itself once the owner says yes:
`git rm -r drafts` first.

## On launch day
Move, do not copy, and take the line `<meta name="robots" content="noindex" />` out of each page. The files here are one folder deeper: change `../../../` to `../../` in `privacy/` and `terms/`,
and `../../` to `../` in `index.html`.

| Step | C | B | Sells nothing |
|---|---|---|---|
| `privacy/index.html`, `PRIVACY.md` | replace the live ones, **before** the Play forms are sent | keep the live ones | keep |
| `terms/index.html`, `TERMS.md` | new, `canary-camp/terms/` and `canary-camp/TERMS.md` | not needed | not needed |
| Links to the terms: `legal/index.html`, `README.md`, `sitemap.xml`, the list at the foot of every page | add | no | no |
| `index.html` (store button, page details for search engines) | replace the live one | same, but the price in `offers` is the real one, and take out the link to the terms | same without the link to the terms |
| A line about the price in the list on the game page | "Free to start. One purchase opens the rest" | "Pay once. Nothing else is for sale" | "Free" |
| `index.html` of the site | "coming soon" out, store button in, and add the game to the list in the page details (position 6) | same | same |
| `llms.txt` | "Coming soon." becomes "Android. Free to start, one in-game purchase."; add the store link | "Android. Paid.", and its first lines say every game is free: change that | "Android. Free." |
| `games-entry.json` | a row in `more-games/games.json` with a new `updated` date; `canarycamp.png` into `more-games/icons/` | same | same |

For A the privacy text C fits after "One purchase opens the rest" becomes a line about gem packs; the terms need a part on gems (bought gems cannot be moved to another phone unless that is built).

Only after the store page is open to everybody: the button and the More Games row lead nowhere before that.

## Still to replace
- The five screenshots on the live page come from an older build: the pack has no gear in it, and the village stands
  finished with name signs on the first day. New ones come with the store page (branch `store-page` in maxbegin/canary).
- `canarycamp.png` is the game's present icon. Take the final one.
