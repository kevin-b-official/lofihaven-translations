# LofiHaven Translations 🌍✨
Welcome to the official translation repository for **[LofiHaven](https://lofihaven.xyz)**!
LofiHaven is a cozy digital hideaway designed for focus, relaxation, and productivity. Our goal is to make this experience accessible to everyone, regardless of their language. This repository houses the localization files used in the app, and we welcome contributions from the community!
## 📂 Repository Structure
- **`dictionaries/`**: Contains the translation files for each supported language.
  - `en.json`: The source of truth (English).
  - `de.json`: German translations.
  - `ja.json`: Japanese translations.
  - ...and more!
- **`template.json`**: A template file with empty values or English defaults to help you start a new language.
## 🚀 How to Contribute
We'd love your help in translating LofiHaven! You can contribute by adding a new language or improving an existing one.
### Option 1: Improving an Existing Language
1.  **Fork** this repository.
2.  Locate the language file in the `dictionaries/` folder (e.g., `de.json` for German).
3.  Edit the file to correct errors or improve the translation flow.
4.  Submit a **Pull Request** (PR) with your changes.
### Option 2: Adding a New Language
1.  **Fork** this repository.
2.  Copy `dictionaries/template.json` (or `dictionaries/en.json`) and rename it to your target language code (e.g., `fr.json` for French, `es.json` for Spanish).
3.  Translate the values in the JSON file.
    *   **Important:** Do not change the **keys** (the text on the left side). Only translate the **values** (the text on the right side).
4.  Submit a **Pull Request** with your new file!
## 📝 Translation Guidelines
*   **Tone:** Keep it cozy, friendly, and relaxing. LofiHaven is a chill place! ☕
*   **Context:**
    *   `auth`: Login/Signup screens.
    *   `lofi_os`: The desktop interface (Start Menu, Settings).
    *   `dashboard`: The main user dashboard greetings.
    *   `onboarding`: The tour for new users.
    *   `pomodoro`: Timer text.
*   **Variables:** If you see something like `{name}` or `{count}`, keep it exactly as it is! The app replaces these with real data.
    *   *Example:* `"step_counter": "Step {current} of {total}"` -> `"step_counter": "Paso {current} de {total}"`
## 🤝 Community
Join our [Discord Server](https://discord.gg/EK7n8SsPVH) to discuss translations, ask questions, or just hang out!
---
*Thank you for helping us make LofiHaven a global home for focus and relaxation.* 💜