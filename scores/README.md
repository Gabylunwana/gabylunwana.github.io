# Hymn scores

The Efik Hymn Book apps read `index.json` in this folder to find sheet music.
New scores appear in the apps within a few minutes of being published — no app update needed.

## Adding a score

1. Put the file in this folder, named after the hymn number, e.g. `012.pdf` or `012.jpg`.
   PDF is best; JPG/PNG photos also work. Keep files under ~10 MB.
2. Add an entry to `scores` in `index.json`:

```json
{
  "version": 1,
  "scores": [
    {
      "hymn": 12,
      "file": "012.pdf",
      "type": "pdf",
      "credit": "Arranged by … — shared by St. Mary's choir"
    }
  ]
}
```

- `hymn`: the hymn number shown in the app.
- `file`: the file name in this folder.
- `type`: `pdf` or `image`.
- `credit`: optional, shown under the score.

Only publish scores you have permission to share, or that are in the public domain.
