# jelly-tui

A terminal client for [Jellyfin](https://jellyfin.org) movies and TV: stream when
you're online, download when you're not.

> **Status: planning.** Nothing works yet. This README describes what's being built.

## Why

Terminal Jellyfin clients for video stream through mpv,
but none of them can download for offline viewing.

## Planned features

**Streaming**
- Browse libraries, series → seasons → episodes, search
- Continue Watching and Next Up
- Play in [mpv](https://mpv.io) with your own mpv config
- Watch progress reported back to Jellyfin, so you resume where you left off

**Downloads**
- Download an episode, a season or a movie in the background, with a queue
- Choose the **original file** or a **smaller copy converted by the server** at a
  bitrate you pick (e.g. 4 Mbit/s instead of a 15 Mbit/s BluRay rip)
- Several files at once, resumable after a dropped connection
- External subtitles downloaded with the media

**Offline**
- Works with no server reachable: browse and play only what's downloaded
- Watch progress made offline is saved locally and sent to the server when it's
  reachable again
- Delete watched downloads to free space

## Stack

- Go, with [Bubble Tea](https://github.com/charmbracelet/bubbletea),
  [Bubbles](https://github.com/charmbracelet/bubbles) and
  [Lip Gloss](https://github.com/charmbracelet/lipgloss) for the TUI
- `net/http` against the Jellyfin REST API
- mpv as the player, controlled over its JSON IPC socket
- SQLite (pure Go, `modernc.org/sqlite`) for the local download and offline state

## Requirements

- A Jellyfin server (developed against 12.x)
- `mpv` on your `PATH`
- Go, to build from source

## Roadmap

1. **First loop:** log in, list Continue Watching, play an item in mpv, and see its
   progress appear in the Jellyfin web UI
2. Library browsing and search
3. Downloads: queue, parallel transfers, resume, converted copies, subtitles
4. Offline mode and progress sync
5. Polish: themes, posters in terminals that support images, config options

## License

[MIT](LICENSE)
