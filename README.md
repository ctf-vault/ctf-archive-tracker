# Public CTF Tracker

The page reads one JSON file from `sources/`. With no `source` query parameter, it loads `sources/id.json`. `?source=my` loads `sources/my.json` when that id is listed in the page. An unknown id also loads `sources/id.json`.

Replace a file in `sources/` to update that archive's feed. When you add a file, add its id to the source list in `index.html`.

Writeups and winners are shown only when the selected feed includes them.

Serve this directory:

```sh
python3 -m http.server
```
