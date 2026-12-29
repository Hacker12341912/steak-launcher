# Steak Networks Launcher

A single-page, Seahawks-themed launcher that discovers HTML games from:

- [Offline-HTML-Games-Pack](https://github.com/Hacker12341912/Offline-HTML-Games-Pack)
- [steaksource](https://github.com/Hacker12341912/steaksource)

It searches by title, excludes the source launchers, and removes duplicates by comparing case-insensitive titles with whitespace ignored. When both repositories contain the same title, Offline-HTML-Games-Pack is preferred. Steaksource's leading `cl` filename prefix is removed from displayed titles. Astra's game titles and IDs are loaded from its catalog and deduplicated against the repository games.

The source repositories do not include standalone game thumbnails, so cards use generated Seahawks-colored artwork. Games open inside the current tab with an in-page back/fullscreen bar; their URLs are not shown as clickable links. GN Math opens its wildcard host in the player using a fresh random 16-character subdomain. Astra game cards use a fresh randomized wildcard host with the game's catalog ID appended as its path.

## Change hosting URLs

Edit the configuration near the beginning of `index.html`:

```js
const GAME_HOSTS = {
  steaksource: "https://cdn.jsdelivr.net/gh/Hacker12341912/steaksource@main/",
  offlinePack: "https://cdn.jsdelivr.net/gh/Hacker12341912/Offline-HTML-Games-Pack@master/"
};
const GN_MATH = {
  gameHostPattern: "https://*.gn.us-west-2.cloud-ip.cc/"
};
const ASTRA = {
  gameHostPattern: "https://*.astra.seahawks.cloud-ip.cc/",
  catalogUrl: "https://cdn.handsupeducation.org/api/cg/games"
};
```

For the two GitHub repositories, replace their roots with GitHub Pages or another static-host root and keep the trailing slash. The launcher discovers file names through the GitHub API, while game HTML opens inside an iframe from the configured roots. Change the `*` in `GN_MATH.gameHostPattern` or `ASTRA.gameHostPattern` to adjust each randomized host pattern. Astra's catalog URL is used only to read titles and game IDs; game cards open through the wildcard host.

## Publish

Enable GitHub Pages for this repository from its `main` branch and `/ (root)`, then open the published `index.html`.
