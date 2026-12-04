# desk-home

Home screen page for my desk tablet (clock, weather, music, light controls).

Live at https://anthonytudang.github.io/desk-home/

## My playlists

The playlist buttons on the page come from `playlists.json`. To change them, open that file on GitHub, click the pencil, and edit. Each entry is a name and a link (a single video, a playlist or a Mix), separated by commas. Leave the name empty ("") to use the video title:

```json
[
  {"name": "Lofi", "link": "https://www.youtube.com/playlist?list=..."},
  {"name": "Focus", "link": "https://www.youtube.com/playlist?list=..."}
]
```

Playlists must be public or unlisted. Changes show on the tablet within about 10 minutes after a reload.
