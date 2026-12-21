# Seller dig

Dig through Discogs records with the keyboard: load a list, play each record's YouTube videos, keep the ones you want.

**Open it:** https://machmar-claude.github.io/seller-dig/

## What you can dig

Type a seller name, or paste any of these Discogs links into the box:

| Link | Digs |
|---|---|
| `discogs.com/seller/NAME` | that seller's stock, with their prices and conditions |
| `discogs.com/artist/…` | an artist's discography |
| `discogs.com/label/…` | a label's catalogue |
| `discogs.com/master/…` | every pressing of one album |
| `discogs.com/wantlist?user=NAME`, `discogs.com/mywantlist` | a wantlist (public, or your own) |
| `discogs.com/user/NAME/collection` | a collection (public, or your own) |
| `discogs.com/lists/…` | a user list |
| `discogs.com/search/?…` | the results of a Discogs search (style, genre, year, country, format…) |

For everything except seller stock, the price is the **median asking price across the album's pressings**: the Discogs API gives each pressing's lowest price, not every listing, so it takes the median of the lowest prices of the 8 most-owned pressings that are for sale. With **Vinyl** ticked only vinyl pressings count. `-- EUR` means nobody is selling it. **Has vinyl** hides releases that never came out on vinyl. In a label's catalogue, releases of the same album share one row, marked `×3 ▾`: click it to play it and see the releases, then click one to switch to it.

Everything runs in your browser. You need a free Discogs personal access token: press **Get token** on the page for a step-by-step guide with screenshots. The token, your filters, your kept lists and where you left off (record and track) are stored only in your browser's local storage on this site; reopening the page picks up at the same record. The loaded list is saved too, so reopening is instant; it then re-checks with Discogs in the background and removes records that have sold since (lists over 4000 records aren't saved and reload the normal way). **Dig** always starts a fresh list.

## Keys

| Key | Does |
|---|---|
| ↑ / ↓ | previous / next record |
| ← / → | previous / next track |
| J / L | back / forward 5 s |
| K or Space | play / pause |
| number row, left to right (13 keys) | jump from the start to ~92% of the track |
| S | keep the record |
| O | open the listing, or where to buy it, on Discogs |
| M | mute |
| Q | 144p / full quality |

In the Kept list, ↗ (next to ✕) opens a record on Discogs and the cart next to it adds that listing to your Discogs cart (log in to Discogs in the same browser first). In Firefox both open behind the page, so you can click several in a row; Chrome and Edge only do that if you hold Ctrl. The cart next to 🗑 adds every kept listing, each in its own tab: allow pop-ups for this page first, or the browser opens only one. Only seller listings can go in the cart. Click anywhere else on a row to play it here: ↑ / ↓ then walk the kept list instead of the records, until you click a record in the records list. While you walk it, S unkeeps the record on screen: its row turns dotted and stays put until you move on (S again keeps it). 🗑 shows the records you kept and then removed, and ↑ / ↓ then walk that list instead (S there keeps a record again): ↺ keeps one again, Clear empties the list.

**Right-click** a record in Records or Kept for its menu: play it, add it to kept or remove it, add it to the cart, open its listing or release page, copy its link. It works on any row without playing it first.

**Genre** takes any number of genres; › next to a genre opens its styles.

**▾** next to the link box lists what you dug before. Each list keeps its own kept records, filters and place: pick one to go back to it, ✕ forgets it.
