# <img src="assets/icons/icon-192.png" alt="" width="36" height="36"> MovieDeck

Browse trending movies and series, watch trailers, and pick up where you left off. MovieDeck saves your watchlist, viewing history, and preferences in your browser.

[**Open MovieDeck**](https://moviedeck.xyz/) · [Android app](https://moviedeck.xyz/app/) · [Run locally](#run-locally) · [Keyboard shortcuts](#keyboard-shortcuts)

![MovieDeck home page with a featured title and ranked posters](assets/screenshots/home.jpg)

## Find something to watch

- **Browse** today's picks and the weekly Top 10, or explore by genre, region, streaming service, studio, or collection.
- **Search** for a movie, series, or person. Filter by type, genre, and year, then sort by popularity, rating, or release date.
- **Try Surprise Me** when you can't decide. Choose movies, series, or either, and pick a few genres. The dice button also works while you're watching.
- **Save a title** to your watchlist or return to a series from Continue Watching.

## Playback and settings

Open a poster to see the player, episode list, cast, trailers, and recommendations. On desktop, you can collapse both sidebars to give the video more room.

MovieDeck offers **11 servers**. VidLink is the default for new visitors. You can switch servers under the player or choose a preferred server in Settings. VidRift shows a download option when a file is available.

Settings also lets you turn poster ratings and the details panel on or off, back up or restore your watchlist and history, and choose a theme. **Mono** is the default. The other options are Cyberpunk Pink, Neon Cyan, Cinema Red, and Neon Green.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `/` | Open search |
| `N` | Next episode |
| `P` | Previous episode |
| `Esc` | Close the current menu, dialog, or player |
| `?` | Show all shortcuts |

## Android app

[Installation guide](https://moviedeck.xyz/app/) · [Latest APK release](https://github.com/itzzharshil/MovieDeck/releases/latest)

The Android app opens MovieDeck full screen, rotates video to landscape, and blocks pop-up ads. It loads the live site, so most updates appear without reinstalling the APK.

## Run locally

MovieDeck uses HTML, CSS, and JavaScript. You need Git and Python 3 for the commands below. There's no build step or application server to configure.

```bash
git clone https://github.com/itzzharshil/MovieDeck.git
cd MovieDeck
python3 -m http.server 5173
```

Open [localhost:5173](http://localhost:5173). The catalog and player need an internet connection.

## Project structure

| Path | What it contains |
| --- | --- |
| [index.html](index.html) | App shell, navigation, and player |
| [script.js](script.js) | Routing, TMDB requests, search, playback, and settings |
| [style.css](style.css) and [ui.css](ui.css) | Themes, responsive layouts, and loading states |
| [assets/](assets/) | Icons, screenshots, and [styles for static pages](assets/seo.css) |
| [sw.js](sw.js) and [manifest.json](manifest.json) | Service worker and web app installation settings |
| [404.html](404.html) | Page shown for missing links |
| [tools/build_seo.py](tools/build_seo.py) | Static page and sitemap generator |

### How pages load

Each view has a shareable URL. For example, [this episode link](https://moviedeck.xyz/?tv=1396&s=1&e=1) opens a series at season 1, episode 1.

The first rows load immediately. Other rows fetch titles as they approach the screen. Skeletons reserve space while artwork loads, and the slideshow preloads its backdrops. MovieDeck caches service, studio, and collection data for a week to reduce API requests.

### Static pages

A [daily GitHub Actions workflow](.github/workflows/seo-pages.yml) generates HTML pages for movies, series, genres, collections, and people. Search engines can read these pages without running the app. The generator also updates the sitemap.

To run it locally from the repository root, use `python3 tools/build_seo.py`.

## Ideas for later

- Sync watchlists across devices.
- Filter titles by actor, director, or rating.
- Offer consistent playback controls across servers.

## Credits

Built by [Harshil](https://github.com/itzzharshil) with [Font Awesome](https://fontawesome.com/) icons and [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans).

Movie and TV data comes from [TMDB](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.

MovieDeck doesn't host media. Streams come from third-party services.
