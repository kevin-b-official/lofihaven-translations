# Contributing to LofiHaven Translations
Thank you for your interest in contributing! Here are a few technical guidelines to ensure your translations work perfectly in the app.
## JSON Format
*   Ensure strict JSON syntax.
*   Use double quotes `"` for all keys and values.
*   Do not leave trailing commas after the last item in a group.
## Keys & Values
*   **NEVER change the keys.** The app uses these keys to look up the text. If you change a key, the text will disappear!
*   **Variables:** Preserve any variables wrapped in curly braces (e.g., `{count}`).
    *   ✅ Correct: `Sessions: {count}` -> `Sitzungen: {count}`
    *   ❌ Incorrect: `Sessions: {count}` -> `Sitzungen: {anzahl}` (The app won't recognize `{anzahl}`)
## Workflow
1.  Fork the repo.
2.  Create a branch: `git checkout -b translation/french`
3.  Commit your changes: `git commit -m "Add French translation"`
4.  Push and create a PR.
We will review your PR as soon as possible. Thank you!