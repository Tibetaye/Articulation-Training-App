# Articulate: articulation training app

A single-page web app for speaking practice. It is built around a four-phase method:

1. Breath control and clarity
2. Pronunciation and enunciation
3. Voice modulation and expression
4. Flow

It also has therapy-style drills, lessons, an interview question bank, mock interviews, a place to log and explain work you did with AI, and progress charts.

## Live app

https://tibetaye.github.io/articulation-training-app/

## Notes

- The whole app is `index.html`, with no build step. GitHub Pages serves it from the `main` branch.
- The Claude-powered features need the app to run inside Claude. These are feedback scoring, the coach, mock interviewers, voice, dictation and account storage.
- On GitHub Pages, those features show a notice instead. Everything else works, and progress is saved in your browser.
