# Tool sets of Tendira

Tendira for Windows installs the tools that its tasks use (for example Python packages,
FFmpeg and yt-dlp) from the places where their makers publish them. A tool set is the list
of the versions that the app installs, with the SHA-256 of each download.

The releases of this repository hold these lists: one file, `toolkit.v1.json`, in each
release. Once a day the app reads the newest one:

    https://github.com/tendira-ai/tendira-toolkit/releases/latest/download/toolkit.v1.json

Each file is signed with Ed25519. The app holds the public key and takes only a file that
this key signed. The app's own code is not updated this way: it changes only through the
Microsoft Store.

This repository holds no tools and no code.
