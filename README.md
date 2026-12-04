# evcc with built web UI

Publishes [evcc-io/evcc](https://github.com/evcc-io/evcc) with the built web UI (`dist/`) committed, so `go build github.com/evcc-io/evcc` (and gokrazy's `gok`) works straight from the Go module proxy, without Node.

This branch holds only the workflow. Published versions are upstream's history plus one commit adding `dist/` and removing `.github/`:

- upstream release tag `X.Y.Z` → tags `X.Y.Z` and `vX.Y.Z` (Go needs the `v`); existing tags are never overwritten
- upstream branch → force-pushed to branch `dist`

`go.mod` keeps `module github.com/evcc-io/evcc`; consume via `replace`:

```
go mod edit -replace github.com/evcc-io/evcc=github.com/joneskoo/evcc@vX.Y.Z
```

Run: Actions → *Publish evcc with built UI* → Run workflow (`ref` empty = latest upstream release).
