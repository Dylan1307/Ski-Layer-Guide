# Ski-Layer-Guide

A small web app that suggests what to wear skiing for the forecast temperature. It is made for the iPhone Home Screen and works offline.

- `app/` holds everything that Netlify publishes.
- Gear is saved in the phone's local storage, not here. `STARTER` in `app/index.html` is only the list shown the first time the app opens.
- For every update, raise the number in `CACHE` in `app/sw.js`. Otherwise phones keep showing the old version.
