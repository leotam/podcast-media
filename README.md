# Podcast audio — Amicus AI Research

Public MP3 hosting for the podcast feed at <https://leotam.github.io/podcast.xml>.

- Files live in `episodes/<YYYY-MM-DD>-<slug>.mp3`.
- Served by GitHub Pages at `https://leotam.github.io/podcast-media/episodes/<file>.mp3`
  with `Content-Type: audio/mpeg`, which is what Apple Podcasts and Spotify require
  (GitHub **Releases** serve `application/octet-stream`, which they reject).
- Nothing secret belongs here; every file is a published NotebookLM Audio Overview.
