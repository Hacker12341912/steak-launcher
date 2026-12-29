# Steak Networks Launcher

A single-page, Seahawks-themed launcher that discovers HTML games from:

- [Offline-HTML-Games-Pack](https://github.com/Hacker12341912/Offline-HTML-Games-Pack)
- [steaksource](https://github.com/Hacker12341912/steaksource)
- The shared GN Math zone catalog used by [mathematics.html](https://s3.amazonaws.com/prageru-server/mathematics.html) and [Genizymath](https://genizymath.github.io/index.html)
- The standalone [GN Math Practice](https://genizy-math.vercel.app/) page

It searches by title, excludes the source launchers and external links, and removes duplicates by comparing case-insensitive titles with whitespace ignored. When sources contain the same title, Offline-HTML-Games-Pack is preferred, followed by steaksource and GN Math. Steaksource's leading `cl` filename prefix is removed from displayed titles.

Games open inside the current tab with an in-page back/fullscreen bar; their URLs are not shown as clickable links. GN Math cards try the randomized wildcard in a new tab, then the static `/iframe/{game-file}` route, and finally the CDN HTML mirror. The static route matches each GN Math page's "Open in New Tab" button. The wildcard is also tried first for artwork; covers fall back to the catalog CDN when it is unavailable. Other games use generated Seahawks-colored artwork. The GN Math Practice card opens the hosted single-file page in a new tab.

## Change hosting URLs

Edit the configuration near the beginning of `index.html`:

```js
const GAME_HOSTS = {
  steaksource: "https://cdn.jsdelivr.net/gh/Hacker12341912/steaksource@main/",
  offlinePack: "https://cdn.jsdelivr.net/gh/Hacker12341912/Offline-HTML-Games-Pack@master/",
  gnMathSite: "https://genizymath.github.io/",
  gnMathFiles: "https://cdn.jsdelivr.net/gh/freebuisness/html@main/",
  gnMathCovers: "https://cdn.jsdelivr.net/gh/freebuisness/covers@main/"
};
const GN_MATH = {
  gameHostPattern: "https://*.gn.us-west-2.cloud-ip.cc/",
  catalogUrl: "https://cdn.jsdelivr.net/gh/freebuisness/assets@main/zones.json",
  practiceUrl: "https://genizy-math.vercel.app/"
};
```

For the GitHub repositories, replace their roots with GitHub Pages or another static-host root and keep the trailing slash. The launcher discovers file names through the GitHub API. GN Math titles and file paths come from its shared JSON catalog; game cards try the randomized wildcard first, then the static `/iframe/{game-file}` endpoint, and finally the CDN HTML file as a text/html Blob. GN Math artwork is also tried on the wildcard, with cover images falling back to the configured CDN. The separate practice page opens from its configured URL. Change the `*` in `GN_MATH.gameHostPattern` to adjust the randomized GN Math host pattern.

## Publish

Enable GitHub Pages for this repository from its `main` branch and `/ (root)`, then open the published `index.html`.
