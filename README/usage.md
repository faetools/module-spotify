Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-spotify
```

Then give `spotify/track` the ID in the song's address, here `https://open.spotify.com/track/7cdy4PbCdDZZNjyxoZyE0c`:

```go-html-template
{{< spotify/track 7cdy4PbCdDZZNjyxoZyE0c >}}

{{< spotify/track id=7cdy4PbCdDZZNjyxoZyE0c size=normal theme=1 >}}
```

`size` is `compact`, if not set, or `normal`, or give a `height` in pixels. `theme` is `0`, if not set, or `1`, as Spotify numbers its colours.
