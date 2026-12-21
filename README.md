# Discography dives

A phone-first app for rating discographies release by release and ranking bands into S to D tiers.

It runs entirely in your browser. There is no account, no server and no tracking. Install it to your home screen and your ratings stay on your device.

> Not affiliated with RateYourMusic, MusicBrainz or Cover Art Archive. The tier cut-offs are modelled on RYM's 5-star scale.

## What it does

- **Tier list home screen.** Bands appear as rounded square tiles in S, A, B, C and D rows, sorted by average score. Each tile shows the band name (and a band picture, if you set one) and the average to two decimals.
- **Band pages.** Average of all rated releases, formation year, breakup year if any, and country. Releases are listed chronologically or grouped by type (Album, EP, Live album, Demo and so on). Each release shows its cover, name, year and your score.
- **Add band by search.** Search MusicBrainz, pick the right artist, tick the releases you want, edit anything, and save. Covers are fetched from Cover Art Archive.
- **Queue.** Choose which bands to dive into next and in what order. The home screen shows an "Up next" banner with the band and its next release to rate.
- **Progress signs.** A band with some releases unrated gets a small `rated/total` chip (for example `10/12`). A band with nothing rated gets a dashed "QUEUED" look.
- **Icon size.** The + and - buttons above the tier list scale the tiles, so more bands fit on screen without scrolling. The setting is remembered.
- **A to Z list** of all bands with search.
- **CSV backup and restore.**
- **Works offline** once installed. Only band search and cover fetching need a connection.

## Install

Open the app's address in your phone's browser:

**https://kubwrzo.github.io/discog-dive/**

Then add it to your home screen so it opens full screen like a normal app and works offline:

- **Android (Chrome):** menu > **Install app**.
- **iPhone (Safari):** Share > **Add to Home Screen**.

There is nothing to sign up for. Updates arrive automatically the next time you open the app while online.

## Using it

### Scores and tiers

Scores are half stars from 0 to 5. Type `4`, `4.5` or `4,5`. Anything in between rounds to the nearest half.

A band's score is the average of its rated releases. Unrated releases are ignored. Default tiers:

| Tier | Average |
|---|---|
| S | 3,95 and up |
| A | 3,75 to 3,94 |
| B | 3,60 to 3,74 |
| C | 3,45 to 3,59 |
| D | below 3,45 |

You can change the cut-offs under the gear icon. A band lands in the highest tier its exact average reaches.

### Rating quickly

Open a band, tap a score, type it and press the keyboard's arrow (or Enter). The score is saved and the next release's field opens, so you can rate a whole discography without tapping between fields. Tap a release's cover or name to edit its title, year, type, cover or score, or to delete it.

### Adding a band

1. Open the **Add band** tab and search for the band name.
2. Pick the right result. The release list loads from MusicBrainz. Bands with many releases take a few extra seconds because MusicBrainz asks clients to send about one request per second.
3. Review the details. Albums, EPs, live albums, demos, compilations and splits are ticked by default. Singles and other types are not. Edit titles, years and types, untick what you do not want, or add a release by hand.
   - **Type chips** show or hide releases by type, with counts. Only the default types are shown at first.
   - **Filter by title** narrows the list further.
   - **Select shown** and **Deselect shown** tick or untick everything currently visible, so filter first and then select.
   - **Albums only** keeps just the releases typed as Album.
   - Big lists load 150 rows at a time. Use **Show more** for the rest.
4. Tap **Add band**. Covers download in the background.

If the band is not on MusicBrainz, use **Enter details manually**.

### Adding or removing releases later

On a band page, tap **Add or remove releases**. The top list shows everything in the band: untick a release to remove it. Below it, **Load other releases** pulls the band's full list from MusicBrainz (singles, EPs, live albums and so on that you did not import) and shows only the ones you do not have yet. Type chips and **Select shown** work here too. Tick what to add and save. Bands added before this feature are matched on MusicBrainz by name the first time. Removing a release that has a score asks you to tap twice. **Add a release by hand** is still there for anything MusicBrainz does not list.

### Covers and band pictures

- Covers come from Cover Art Archive by default. Releases without one show a lettered placeholder.
- **Fetch missing covers** on a band page retries the ones that failed. In a release's editor, **Choose cover** uploads your own image and **Fetch online** retries that single release.
- To give a band a picture, open one of its releases and tap **Use this cover as the band picture**. It then shows on the tier tile, the A to Z list and the band page.

### Queue

The queue is the list of bands you plan to dive into, in order. A band stays in it until **every release is rated** or until you remove it yourself.

- **Up next** on the home screen shows the first band in the queue and the next release to rate (the earliest release without a score), plus how many are already rated. On the band page, that release carries a NEXT label.
- Add a band to the queue from its page (**Add to queue**), or tick **Add to my queue** when adding a new band. **Remove from queue** takes it out again, and **Make next** moves it to the front.
- Tap **Queue** on the home screen to reorder with the arrows or **Top**, remove bands with the cross, or add bands that are not queued yet.
- A band you have only partly rated stays in the queue, and the banner keeps pointing at its next unrated release. When the last release gets a score, the band leaves the queue by itself.

## Your data and backups

Everything is stored in your browser's IndexedDB on that device. Nothing is sent anywhere except the MusicBrainz and Cover Art Archive requests described below.

Because there is no server, **export a CSV regularly** (gear icon > **Export CSV**). Browsers can clear site data, a lost phone takes the data with it, and iPhones may clear data for sites that are not added to the home screen. **Import CSV** merges a file into what is already there, so it also works for moving to a new phone.

CSV columns:

| Column | Meaning |
|---|---|
| `band`, `country`, `formed`, `disbanded` | Band details |
| `release`, `type`, `year`, `date` | Release details |
| `score` | Your score, blank if unrated |
| `musicbrainz_id` | Release group ID, used to re-fetch covers |
| `band_picture` | `1` on the release used as the band picture |
| `queue_position` | Position in the queue, blank if not queued |
| `artist_mbid` | MusicBrainz artist ID, used to load more releases later |

Covers are not stored in the CSV. After an import the app re-fetches them from Cover Art Archive for releases that have a MusicBrainz ID. Covers you uploaded yourself are not restored.

## Network use and etiquette

- **MusicBrainz API** for band search and release lists. Requests are spaced at least 1.2 seconds apart and retried with backoff if MusicBrainz says it is busy.
- **Cover Art Archive** for covers, two at a time with a short pause.
- Nothing else leaves your device. Fonts are bundled, so there are no third-party font requests.

MusicBrainz asks API clients to identify themselves with a User-Agent header. Browsers do not let web pages set that header, so this app cannot. The traffic is light and rate-limited, but please do not use it to bulk-import large numbers of bands in one go.

## Files

```
index.html            the whole app (HTML, CSS and JavaScript)
sw.js                 service worker for offline use
manifest.webmanifest  install metadata
icons/                app icons
fonts/                bundled web fonts (woff2)
```

There is no build step and no dependencies. To run it locally, serve the folder with any static server, for example `python3 -m http.server`, and open `http://localhost:8000`.

## Credits and licences

- Artist and release data: [MusicBrainz](https://musicbrainz.org). Core data is available under CC0.
- Cover art: [Cover Art Archive](https://coverartarchive.org). Individual images keep their own rights, and this app only stores them on your own device for personal use.
- Fonts: Big Shoulders Display, IBM Plex Sans and IBM Plex Mono, bundled from Fontsource under the SIL Open Font License 1.1.
- The app code has no licence attached yet. If you publish a copy, add a `LICENSE` file of your choice.
