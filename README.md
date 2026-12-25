# Dictionary — Vanilla JavaScript

A responsive dictionary web app built with plain HTML, CSS and JavaScript. Look up an English word and get its part of speech, phonetic transcription, definition, example and audio pronunciation.

**Live demo:** https://shubhamkr33142612.github.io/dictionary/

## Features

- Word lookup via the [Free Dictionary API](https://dictionaryapi.dev/)
- Shows part of speech, phonetic text, first definition and usage example
- Audio pronunciation button (when the API returns audio)
- Typewriter intro animation and responsive centered layout
- Friendly error message when a word is not found

## Tech

HTML · CSS · vanilla JavaScript (`fetch`, `Audio`) · Free Dictionary API · Font Awesome · Google Fonts (Poppins)

## Run locally

No build step — open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

An internet connection is needed for the dictionary API and CDN assets.

## Files

- `index.html` — markup
- `style.css` — styling
- `script.js` — API call, result rendering and audio playback

## Notes

Practice project (2025). `index.html` includes a legacy Tawk.to chat-widget snippet — remove it if you don't need live chat.
