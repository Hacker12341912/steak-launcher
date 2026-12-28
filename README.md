# Steak Networks Launcher

A single-page, Seahawks-themed launcher that discovers HTML games from:

- [Offline-HTML-Games-Pack](https://github.com/Hacker12341912/Offline-HTML-Games-Pack)
- [steaksource](https://github.com/Hacker12341912/steaksource)

It searches by title, excludes the source launchers, and removes duplicates by comparing case-insensitive titles with whitespace ignored. When both repositories contain the same title, Offline-HTML-Games-Pack is preferred. Steaksource's leading `cl` filename prefix is removed from displayed titles.

The source repositories do not include standalone game thumbnails, so cards use generated Seahawks-colored artwork. Games open inside the current tab with an in-page back/fullscreen bar; their URLs are not shown as clickable links. GN Math opens its wildcard host in the same player using a fresh random 16-character subdomain. Its games are not listed individually because a readable GN Math catalog was unavailable.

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
```

For the two GitHub repositories, replace their roots with GitHub Pages or another static-host root and keep the trailing slash. The launcher discovers file names through the GitHub API, while game HTML opens inside an iframe from the configured roots. Change the `*` in `GN_MATH.gameHostPattern` to adjust the randomized GN Math host pattern.

## Publish

Enable GitHub Pages for this repository from its `main` branch and `/ (root)`, then open the published `index.html`.
