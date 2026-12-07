# FreeTeeVee

A responsive, ad-free streaming discovery site inspired by modern streaming catalogues. FreeTeeVee does not host or extract video. It links viewers to official creator or service pages.

## Run it

Open `index.html` in a modern browser, or serve this folder with any static web server. There is no build step, account, API key, tracking code, or paid dependency.

## Add a catalogue source

Use **Add a source** and provide either a public HTTPS JSON URL or paste JSON. URL feeds must return JSON and allow browser CORS access. Each record needs a title and one of `officialUrl`, `torrentUrl`, or `magnetUrl`. For torrents, `torrentUrl` is an HTTPS `.torrent` file and `magnetUrl` is a BitTorrent magnet URI with an `xt=urn:btih:` info hash. Direct `.torrent` URLs must use HTTPS; magnet links must include a valid BitTorrent info hash. Posters and other metadata are optional. The app stores source details and catalogue entries in that browser's local storage. You can also enter a single magnet or `.torrent` URL directly; the source name is used as its title.

A sample feed is in `examples/catalog.json`. Supported records look like this:

```json
{
  "items": [
    {
      "title": "Sintel",
      "year": 2010,
      "type": "Movie",
      "genre": "Animation",
      "officialUrl": "https://studio.blender.org/projects/sintel/"
    }
  ]
}
```

FreeTeeVee supports user-provided magnet and `.torrent` links, but does not scrape add-ons or resolve third-party stream results (including Torrentio), host video, or play torrents inside the browser. Magnet links open in a compatible torrent app and `.torrent` URLs open as external links. Add only content you own or are authorised to share; a link does not grant distribution rights.

## Included sources

- Blender Studio open movie project pages.
- NASA+ for NASA's free, ad-free streaming catalogue.

Provider catalogs, playback, licensing, regional access, and third-party ads are controlled by each source and may change. Check the source's current terms and availability before watching. FreeTeeVee itself contains no ad slots or ad scripts.

## Features

- Responsive desktop and mobile layout.
- Search, genre filters, movie/TV navigation, and a saved list stored in local browser storage.
- Featured carousel and title details with direct official-source links.
- User-added catalogue feeds stored locally in the browser.
- Authorised BitTorrent magnet and `.torrent` links that open in the user’s torrent app.
