# Ski-Layer-Guide

A small web app that suggests what to wear skiing for the forecast temperature. It is made for the iPhone Home Screen and works offline.

- `docs/` holds the app. GitHub Pages publishes it from the `main` branch at https://dylan1307.github.io/Ski-Layer-Guide/.
- Gear is saved in the phone's local storage, not here. `STARTER` in `docs/index.html` is only the list shown the first time the app opens.
- For every update, raise the number in `CACHE` in `docs/sw.js`. Otherwise phones keep showing the old version.
