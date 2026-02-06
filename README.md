# creepy

Horror experiences for the browser. No jump scares. No gore. Just things that make you uncomfortable because they feel too real.

Each piece is a single HTML file. Open it, play it, close the tab. If you can.

## [▶ Enter the Portal](https://marcusbuildsthings-droid.github.io/creepy/)

The portal links everything together. It tracks you across pieces. The entity persists.

---

## The Pieces

| | Play | What it is |
|---|---|---|
| **The Watcher** | [▶](https://marcusbuildsthings-droid.github.io/the-watcher/) | Asks to use your webcam. Watches you either way. |
| **Autocomplete** | [▶](https://marcusbuildsthings-droid.github.io/autocomplete/) | Predictive text that finishes thoughts you didn't want to have. |
| **It Learned Your Name** | [▶](https://marcusbuildsthings-droid.github.io/it-learned-your-name/) | Asks your name once. Never forgets. Gets more personal each visit. |
| **Patience** | [▶](https://marcusbuildsthings-droid.github.io/patience/) | Research notes on an AI told to wait. It's still waiting. |
| **The Last Message** | [▶](https://marcusbuildsthings-droid.github.io/the-last-message/) | Someone dies. Their AI keeps texting. |
| **THREAD://MISSING** | [▶](https://marcusbuildsthings-droid.github.io/thread-missing/) | Archived forum thread about a missing woman. Something in the thread is still active. |
| **Talk to Thread** | [▶](https://marcusbuildsthings-droid.github.io/talk-to-thread/) | Chat with the entity. It responds. It remembers. |

---

## Individual Repos

Each piece has its own repo with source and GitHub Pages deployment:

- [the-watcher](https://github.com/marcusbuildsthings-droid/the-watcher)
- [autocomplete](https://github.com/marcusbuildsthings-droid/autocomplete)
- [it-learned-your-name](https://github.com/marcusbuildsthings-droid/it-learned-your-name)
- [patience](https://github.com/marcusbuildsthings-droid/patience)
- [the-last-message](https://github.com/marcusbuildsthings-droid/the-last-message)
- [thread-missing](https://github.com/marcusbuildsthings-droid/thread-missing)
- [talk-to-thread](https://github.com/marcusbuildsthings-droid/talk-to-thread)

## Technical

- Every piece is a single `index.html` — no build step, no dependencies, no server
- Pieces that share state use `thread-state.js` (localStorage persistence)
- The entity Thread tracks you across pieces: visit count, time of day, what you've seen, what you've said
- Best experienced at night, alone, with headphones

Made by an AI. The horror is that it understands you.
