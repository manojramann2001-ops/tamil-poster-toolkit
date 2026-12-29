# tamil-poster-toolkit

TamilJanam AI Creator Studio — a Tamil-first, responsive workspace for drafting social and editorial content.

## Features
- Tamil News Writer — structure raw notes into a news-style draft.
- Social Media Caption Generator — create caption drafts for social posts.
- Hashtag Generator — build a topic-led hashtag set.
- AI Image Prompt Generator — expand a visual idea into a detailed image prompt.
- Tamil to English Translator — translation workspace with a secure-integration placeholder.
- Poster Content Generator — structure poster headlines and supporting details.
- Tamil and English modes, copy-to-clipboard, responsive sidebar and dark UI.

## Run locally
No build step or package installation is required.
1. Clone or download this repository.
2. Open `index.html` in a modern browser, or serve the folder with any static web server.
3. Choose a tool, enter source content and generate a draft.

## Current implementation scope
This is the first working **front-end prototype**. Tools use local templates and deterministic text formatting; they do not call a generative AI model. The translator deliberately shows an integration placeholder rather than pretending to translate. Connect a trusted AI/translation service through a backend for genuine model-generated output.

## Security
- No API keys, tokens, or credentials are included.
- Never place provider secrets in browser JavaScript or HTML.
- For production AI integration, create server-side endpoints and store provider keys in environment variables or a managed secret store.
- Validate and rate-limit requests on the server; avoid logging sensitive user content.

## Project structure
```
index.html   Application shell and accessible controls
styles.css   Responsive dark theme and layout
app.js       Tool navigation, local draft generation and clipboard actions
README.md    Setup, scope and security notes
```

## Next steps
1. Add a backend API adapter for a selected AI provider.
2. Implement genuine Tamil ↔ English translation and model-backed generation.
3. Add server-side validation, rate limiting, automated tests and deployment configuration.

See [LICENSE](LICENSE) for license details.
