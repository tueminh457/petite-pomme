# Petite pomme

French flashcards, a French–English dictionary with sound, a goal tracker, and notes with reminders. Plain HTML, with no build step.

- `index.html`: the whole app
- `grammar.js`: grammar notes and practice questions
- `plan.js`: the 51-week plan from A1 to B1 (lessons, words, readings, speaking and writing tasks)
- `dict.json`: 6,100 dictionary words
- `clips.json`, `audio/`: recorded pronunciation; `clips.json` gives each clip's length in bytes

Progress is kept in the browser. To sync devices, open "Sync phone and computer" at the bottom of the page and add a GitHub key that has only the `gist` permission. Never commit that key.

## Credits

- Meanings: Wiktionary, via Vuizur/Wiktionary-Dictionaries (CC BY-SA 3.0), shortened and filtered. `dict.json` is shared under the same licence.
- Word frequency and noun genders: Lexique 3 (CC BY-SA 4.0)
- Pronunciations: open-dict-data/ipa-dict
- Voice: Piper `fr_FR-siwis-medium`, trained on the SIWIS French Speech Synthesis Database (CC BY 4.0)
