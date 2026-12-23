# Reels Studio (GitHub Pages)

This folder is the dashboard as a static page for GitHub Pages. It does no rendering itself: it talks to the reels engine running on your own computer.

1. On your computer, in the engine folder: `python reels.py app`
2. Open the Pages site, go to **Connect**, keep `http://127.0.0.1:8765`, and type the pairing code the app printed.

The engine only accepts pages listed in `app.allowed_origins` in `config/settings.yaml` (any `*.github.io` by default), and only with the pairing code. Use Chrome or Edge; Safari blocks websites from reaching your own computer.
