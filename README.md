# FreeTeeVee

A responsive, ad-free streaming discovery site inspired by modern streaming catalogues. FreeTeeVee does not host or extract video. It links viewers to official creator or service pages.

## Run it

Open `index.html` in a modern browser, or serve this folder with any static web server. There is no build step, account, API key, tracking code, or paid dependency.

## Add a catalogue source

Use **Add a source** and provide either a public HTTPS JSON URL or paste JSON. URL feeds must return JSON and allow browser CORS access. Each record must include a title and an HTTPS `officialUrl` to the authorised publisher page. Posters and other metadata are optional. The app stores source details and catalogue entries in that browser's local storage.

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

FreeTeeVee treats feeds as metadata catalogues. It does not resolve addons, parse `streams` results, or accept magnet, torrent, playlist, embedded-player, or direct media-file URLs. Add only sources you own or are authorised to use.

## Included sources

- Blender Studio open movie project pages.
- NASA+ for NASA's free, ad-free streaming catalogue.

Provider catalogs, playback, licensing, regional access, and third-party ads are controlled by each source and may change. Check the source's current terms and availability before watching. FreeTeeVee itself contains no ad slots or ad scripts.

## Features

- Responsive desktop and mobile layout.
- Search, genre filters, movie/TV navigation, and a saved list stored in local browser storage.
- Featured carousel and title details with direct official-source links.
- User-added catalogue feeds stored locally in the browser.
