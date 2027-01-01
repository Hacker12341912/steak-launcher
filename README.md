# Steak Networks Launcher

A single-page, Seahawks-themed launcher that discovers HTML games from:

- [Steakoffline](https://github.com/Hacker12341912/Offline-HTML-Games-Pack)
- [steaksource](https://github.com/Hacker12341912/steaksource)
- The shared GN Math zone catalog used by [mathematics.html](https://s3.amazonaws.com/prageru-server/mathematics.html) and [Genizymath](https://genizymath.github.io/index.html)
- Selenite's live game catalog and standalone games from the randomized Selenite wildcard
- The standalone [GN Math Practice](https://genizy-math.vercel.app/) page

It searches by title, excludes the source launchers and external links, and removes duplicates by comparing case-insensitive titles with whitespace ignored. When sources contain the same title, Selenite is preferred, followed by Steakoffline, Steaksource, and GN Math. If any catalog fails to load, its games are omitted while games from the other successfully loaded catalogs remain available. The Selenite dropdown count shows its full playable catalog count before cross-source deduplication. Steaksource's leading `cl` filename prefix is removed from displayed titles.

Every game opens directly in the launcher's player with Back and Fullscreen controls; game URLs are not shown or opened in a separate tab. The player bar shows “Steak Networks” beside the game title during normal launches, and “Powered by Steak Networks” centered in the bar for `?go=gamename` quick launches. Quick launches hide the Back button; game name matching ignores case and spaces. GN Math launches show “Loading may take a while” while trying both randomized wildcard hosts (up to 45 seconds each), then the static `/iframe/{game-file}` route, and finally the CDN HTML mirror loaded as HTML with a base URL for relative assets; the player identifies whether the primary wildcard, fallback wildcard, static host, or CDN mirror worked. Selenite's catalog (`resources/games.json`), covers, and standalone `resources/semag/{directory}/index.html` games load from the same randomized `*.sel.us-west-2.cloud-ip.cc` host; if that host fails for the catalog, the launcher retries through the configured fallback wildcard host. Search includes a source filter for Steakoffline, Steaksource, GN Math, and Selenite, with game counts in the dropdown. The `[!] COMMENTS` placeholder is excluded. The toolbar shows the number of available hosts. GN Math artwork tries both wildcard hosts before falling back to CDN covers. Steakoffline tile images are loaded from the configured `detailed-art` cover archive; Steaksource cards use generated Seahawks-colored artwork. Repository links are omitted from the page footer.

## Change hosting URLs

Edit the configuration near the beginning of `index.html`:

```js
const HOSTS = {
  githubApi: "https://api.github.com/",
  steaksource: "https://cdn.jsdelivr.net/gh/Hacker12341912/steaksource@main/",
  steakoffline: "https://cdn.jsdelivr.net/gh/Hacker12341912/Offline-HTML-Games-Pack@master/",
  steakofflineCovers: "https://cdn.jsdelivr.net/npm/detailed-art/coversv5.zip",
  gnMathSite: "https://genizymath.github.io/",
  gnMathFiles: "https://cdn.jsdelivr.net/gh/freebuisness/html@main/",
  gnMathCovers: "https://cdn.jsdelivr.net/gh/freebuisness/covers@main/",
  gnMathWildcardPattern: "https://*.gn5.seahawks.cloud-ip.cc/",
  gnMathFallbackWildcardPattern: "https://*.gn3.seahawks.cloud-ip.cc/",
  gnMathCatalog: "https://cdn.jsdelivr.net/gh/freebuisness/assets@main/zones.json",
  gnMathPractice: "https://genizy-math.vercel.app/",
  seleniteWildcardPattern: "https://*.sel.us-west-2.cloud-ip.cc/",
  seleniteFallbackWildcardHost: "https://gfdgd.sel.us-west-2.cloud-ip.cc/",
  seleniteCatalogPath: "resources/games.json"
};
```

All service URLs and host roots are centralized in the `HOSTS` object at the beginning of `index.html`. The launcher discovers file names through the GitHub API. GN Math titles and file paths come from its shared JSON catalog; game cards try both randomized wildcard hosts, then the static `/iframe/{game-file}` endpoint, and finally the CDN HTML file as a text/html Blob. GN Math artwork is also tried on both wildcard hosts, with cover images falling back to the configured CDN. The practice page opens in the same in-page player. Change the `*` in either GN Math wildcard pattern to adjust the randomized host patterns.

## Publish

Enable GitHub Pages for this repository from its `main` branch and `/ (root)`, then open the published `index.html`.
