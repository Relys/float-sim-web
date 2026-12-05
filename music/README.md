# The game's music

The mp3s that play round the menus and the riding (`web/music.js`). Put the files here and list
them in `tracks.json`, in the order they play with shuffle off:

```json
{
  "artists": {
    "Some Artist": {
      "links": [
        { "url": "https://www.instagram.com/someartist/" },
        { "url": "https://someartist.bandcamp.com/" }
      ]
    }
  },
  "tracks": [
    { "file": "some-artist-first-track.mp3", "title": "First Track", "artist": "Some Artist" },
    { "file": "some-artist-second-track.mp3", "title": "Second Track", "artist": "Some Artist",
      "links": [{ "label": "The album", "url": "https://someartist.bandcamp.com/album/x" }] }
  ]
}
```

- `theme` (optional, beside `tracks`): the game's own tune, `{ "file", "title", "artist" }` like a
  track. It plays on a loop round the loading, the title and the menus, and the tracks play while
  riding (and over the pause menu). Back in the menus, the theme picks up where it left off. ⏭ in
  the menus goes from the theme to the tracks, until the next time the menus come up. Now:
  `rewheel-theme.mp3`, made from the owner's `rewheel loading 3.wav` (160 kbps, 2026-11-30;
  encoded with Blender's sound mixdown, the only mp3 encoder on this machine).
  The riding's one track now: `rewheel-in-game.mp3`, from the owner's `rewheel in game.wav`
  (160 kbps, 2026-11-30, the same way).
- `file`: the mp3's name in this folder (a folder under it is fine: `album/track.mp3`).
- `artist`: their name as it shows; their `links` (in `artists`) go with every track of theirs.
  The first link is where their name in the player goes; the rest show under it, and every one's
  in Credits › Music.
- A link's `label` is optional: it's read off the address (Instagram, Bandcamp, SoundCloud,
  Spotify, YouTube, Apple Music, TikTok, X, Linktree, Facebook, Patreon; else the site's name).
- Only music the game has the artist's permission to use goes in here: the site's published with
  everything in this folder.

The page reads `tracks.json` each time it loads (no rebuild): a new track is there on the next
reload. A file that's missing or won't play is skipped. `tools/music_check.mjs` checks the list
(`make test-web`): every track's file is here, every link's an http(s) address.

`helicity.png` is not a track: the title screen's "Music by Helicity" badge (index.html `.fr-musicby`,
linking to their Instagram). Made from the artist's own logo, which they supplied for the credit:
192 px, round, grey with transparent corners (11 KB, for phones).
