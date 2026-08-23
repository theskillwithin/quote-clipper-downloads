# Quote Clipper

Remember the line. Find the scene. Keep the clip.

[Download Quote Clipper 2.4 Beta 7](https://github.com/theskillwithin/quote-clipper-downloads/releases/tag/v2.4.0-beta.7)

Quote Clipper searches movies and TV episodes you already have, finds a remembered quote, and opens a precise clip editor. It can search local subtitles, identify an episode from public information, verify the timestamp against your video, and use the item currently playing in Plex.

![Quote Clipper home screen](media/quote-clipper-home.png)

During a search, Quote Clipper spells out whether it is checking the local
index, identifying the episode, locating the exact library file, or listening
near a suggested timestamp.

![Quote Clipper identifying a quote and locating its episode](media/quote-clipper-searching.png)

## "Time is a flat circle"

This search identified *True Detective* S01E05, checked the public subtitle timing against the local episode, and found the spoken line at 00:15:24 with a 100% match.

![Quote search result for Time is a flat circle](media/time-is-a-flat-circle-result.png)

The trim editor previews the scene and lets you drag the start and end points before saving the clip.

![Quote Clipper trim editor](media/time-is-a-flat-circle-preview.png)

## Beta notes

- macOS Apple silicon and Intel, Windows x64, and Linux x64 downloads are provided.
- Python, FFmpeg, ffprobe, and local speech recognition are included. You do not need to install them.
- Your media stays where it is. Quote Clipper reads it to search and create the clip you request.
- Plex is optional. You can use ordinary local, external-drive, or mounted network folders instead.
- When a Plex item is not mounted as a local file, Quote Clipper can explicitly
  download the original from the connected Plex server into its private cache.
- Public quote identification is built in. Codex is not required. Ollama and
  Codex can be enabled separately as optional fallbacks, but both stay off by
  default and show whether their engine is detected first.
- The first beta is pre-release software. Keep your original media files.

The macOS download is signed with an Apple Developer ID and notarized by Apple.
The Windows download is signed with Microsoft Artifact Signing. Windows may
still show a SmartScreen prompt while this new publisher builds reputation.
