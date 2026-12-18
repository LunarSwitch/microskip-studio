# Microskip Studio

Microskip Studio is a local audio audit and flagging tool for DJs. It works downstream of [Antra](https://github.com/anandprtp/Antra): use it to review files that may have downloaded incompletely or contain brief skips, even when the file still opens and plays. It can also audit files from other sources. A flagged cut is a listening cue, not proof of a partial download or its cause.

Scan a music folder or a Rekordbox export, then audition flagged sections in the player. Keep files untouched unless you explicitly choose a file action.

## Next beta workflow

- **Confirm** records a microskip after you listen, without modifying the file.
- **Confirm and edit filename** prefixes the filename with `COR__` without changing its extension or audio contents. Renaming a track can break its existing Rekordbox file link until you relocate it or replace the file.
- **Replacement export** produces a handoff for finding equivalent versions on Spotify. Match the artist, title and mix first; don't assume different edits are interchangeable. The app does not fetch tracks or change Spotify playlists.

## Run from source

Python 3.12 and FFmpeg are required for the source build. Install dependencies with `python -m pip install -r app/requirements.txt`, then run `python app/studio.py`. The Windows portable build supplies its own runtime.

Never commit private audio, exported track logs, local paths or Rekordbox data. This is an independent project and is not affiliated with Antra, Spotify or Rekordbox.
