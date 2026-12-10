# startpage

A one-file start page: a Google search box and a grid of favourite sites.

**Live:** https://ericsfeed.github.io/startpage/

## Features

- **Search or go.** Type a search and press Return to send it to Google. Type a web address (`example.com`, `https://…`, `localhost:3000`, an IP address) to open it directly.
- **Type-ahead to favourites.** After two letters, a grey suggestion shows the matching favourite site; press Return to open it. On a keyboard, Tab or → fills in the name, and Esc dismisses it. Matching checks site names first, then short aliases (for example `ars`, `tm`), then the start of any word in a name.
- **Favourites grid.** Links to the sites in the `SITES` list, each with its favicon (loaded from Google's favicon service).
- **Light and dark mode** follow the system setting.

## Editing

Everything is in `index.html`. To change the favourites, edit the `SITES` array:

```js
['Display name', 'https://example.com/', ['alias1', 'alias2']],
```

Commit and push to `main`; GitHub Pages republishes within a minute or so.

## Using it

- **Mac:** set it as Safari's homepage, and set new windows and new tabs to open with the homepage.
- **iPhone / iPad:** open the URL in Safari, then Share → Add to Favorites or Add to Home Screen. iOS can't use a custom page for new tabs, and it won't open the keyboard automatically, so tap the search box first.

## Known limits

- A dotted term with no spaces that isn't a site (for example `node.js`) is treated as a web address. Add a space or another word to search for it instead.
