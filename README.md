<div align="center">

<img src="assets/icons/icon-512.png" alt="MovieDeck logo" width="110">

# MovieDeck

**Browse, discover and watch movies and series, all in one place.**

[![Live site](https://img.shields.io/badge/Live-moviedeck.xyz-e6007e?style=for-the-badge)](https://moviedeck.xyz)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TMDB](https://img.shields.io/badge/Data-TMDB-01b4e4?style=for-the-badge&logo=themoviedatabase&logoColor=white)

[**Open MovieDeck →**](https://moviedeck.xyz)

![MovieDeck home page](assets/screenshots/home.jpg)

---

## About

MovieDeck is a single-page web app for finding something to watch. You can search, browse trending titles, watch trailers, check the cast and pick up where you left off. Everything is on one page and nothing makes you jump between tabs.

It's built with plain HTML, CSS and JavaScript. There is no framework, no build step and no backend. All the data comes from [The Movie Database (TMDB)](https://www.themoviedb.org/), and your watchlist, history and settings stay in your own browser.

---

## Features

### 🏠 Home

A **hero slideshow** of what's trending today, with the rating, year and type at a glance<br>
**Top 10 This Week** rows for everything, series only and movies only, each with large ranked numbers<br>
**Continue Watching**, which remembers the season, episode and server you were on<br>
**Because you watched**, with picks based on the last thing you played<br>
**Release reminders** with a countdown for titles that aren't out yet<br>
Rows for popular, genre and regional picks that load as you scroll<br>
**Streaming services** (Netflix, Disney+, Prime Video, HBO Max, Apple TV+, Hulu, Crunchyroll and Paramount+), **studios**, and full film **collections** such as Star Wars, Harry Potter and The Lord of the Rings

### ▶️ Watch page

Click any poster and it opens straight into a **dedicated watch page**<br>
**6 servers** to switch between, with your preferred one remembered<br>
**Season and episode picker** with thumbnails, plus next/previous episode buttons<br>
A side panel with the poster, rating, status, network and air date, plus the overview, genres, trailers and cast<br>
**Recommended** titles right below the player<br>
Add to your watchlist, share, or open the stream in a new tab<br>
Both sidebars collapse when you want more room for the video

### 🔍 Search

One search box for movies, series and people<br>
**Filters** for type, genre, year, language, rating, movie length, actor and director, and sorting by popularity, rating or release date<br>
Shows trending titles before you start typing

### ⚙️ Settings

**5 colour themes** (Cyberpunk Pink, Neon Cyan, Cinema Red, Neon Green and Mono). The logo, buttons and even the browser-tab icon change with the theme.<br>
Choose a default server, show or hide ratings on posters, and turn the details panel on or off<br>
**Back up and restore** your watchlist and history, or clear them

### ✨ Extras

**Surprise Me** picks a random title by genre<br>
Works on **phones, tablets and desktops**, with a sidebar on large screens and a compact top bar on mobile

**Keyboard shortcuts**

<table align="center">
  <tr><th>Key</th><th>Action</th></tr>
  <tr><td><code>/</code></td><td>Search</td></tr>
  <tr><td><code>N</code> / <code>P</code></td><td>Next / previous episode</td></tr>
  <tr><td><code>Esc</code></td><td>Close</td></tr>
  <tr><td><code>?</code></td><td>Show all shortcuts</td></tr>
</table>

### 📱 Android app

Get it from [moviedeck.xyz/app](https://moviedeck.xyz/app/) or the [latest release](https://github.com/itzzharshil/MovieDeck/releases/latest)<br>
Full screen, with video that rotates to landscape and ad pop-ups blocked<br>
Loads the live site, so new features show up without an update

---

## Run it locally

You don't need to install anything. Clone the repo and serve the folder:

<div align="left">

```bash
git clone https://github.com/itzzharshil/MovieDeck.git
cd MovieDeck
python3 -m http.server 5173
```

</div>

Then open [http://localhost:5173](http://localhost:5173).

### Project structure

<div align="left">

```
MovieDeck/
├── index.html      # App shell: sidebar, pages, watch page
├── script.js       # Routing, TMDB requests, player, search, settings
├── style.css       # Base styles and themes
├── ui.css          # Current layout: sidebar, rows, watch, search and settings pages
├── sw.js           # Service worker
├── manifest.json   # Installable web app info
├── 404.html        # Not-found page
├── tools/
│   └── build_seo.py  # Builds the crawlable title, genre and sitemap pages
├── movie/ tv/ genre/ collection/ person/  # Generated pages (updated daily by GitHub Actions)
└── assets/         # Images, icons and screenshots
```

</div>

### Pages for search engines

The app fills in its content with JavaScript, so on its own a search engine mostly sees one page. A GitHub Action runs [`tools/build_seo.py`](tools/build_seo.py) every day. It writes a real HTML page for each popular movie and series, such as `/movie/interstellar-157336/`, with the overview, cast, trailer, where to stream and similar titles. It also writes genre pages, "movies in order" pages for film series such as Star Wars and Harry Potter, pages for actors and directors, and `sitemap.xml`. New and changed pages are sent to Bing and other search engines through IndexNow. Pages are never removed, so links that search engines have already indexed keep working.

You can run it yourself with `python3 tools/build_seo.py`.

---

## Challenges

**Staying within API limits.** The home page loads a lot of rows. Rows only fetch once they scroll into view, and the streaming-service, studio and collection data is cached for a week.<br>
**One page, many views.** Home, search, settings and the watch page all live on a single page. Each one has its own URL (for example `?tv=1396&s=1&e=1`), so the back button, sharing and refreshing all work as you'd expect.<br>
**Missing data.** Some titles don't have a poster, trailer or full details. MovieDeck falls back to something sensible instead of leaving gaps in the grid.<br>
**No flashes while loading.** The logo waits for its font before it appears, and the hero preloads its backdrops, so nothing jumps around while the page loads.

---

## Ideas for later

Accounts, so your watchlist syncs across devices<br>
A custom player wrapper so every server looks and works the same

---

## Credits

Movie and TV data from [TMDB](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.<br>
Icons by [Font Awesome](https://fontawesome.com/)<br>
Font: [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans)

*MovieDeck doesn't host any media. All streams come from third-party services.*

Built with ❤️ by Harshil

</div>
