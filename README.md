# MBA Practice PWA

AI-generated practice for MAH MBA CET, NMAT and SNAP. Static, client-side PWA designed for GitHub Pages and iPhone Safari.

## Deploy with GitHub Pages

1. Create a new GitHub repository (public for free GitHub Pages on GitHub Free).
2. Upload the **contents** of this folder to the repository root (so `index.html` is at the root).
3. Open **Settings → Pages**. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
4. Wait for GitHub Pages to publish the site. Open the generated `https://<username>.github.io/<repository>/` URL.
5. On iPhone, open that URL in Safari → Share → Add to Home Screen.

If you use a project repository, keep all asset paths relative (`./...`) as supplied. Do not open `index.html` directly from Files; service workers require HTTPS or localhost.

## Configure AI providers

Open **Engines & settings**, enable a provider, enter its API key and model ID, and use **Test connection**. The Custom provider must expose an OpenAI-compatible `/chat/completions` endpoint over HTTPS. Provider availability and browser CORS policy are controlled by each provider.

**Security:** this is a static client-side application. API keys are stored in this browser's local storage and are sent directly to the selected provider. They are not encrypted by this app and are not protected by a server-side proxy. Use a personal device/browser profile, do not publish keys in source code, and do not use a shared device. Anyone with access to the browser profile may be able to inspect stored keys.

## Product behavior

- MAH MBA CET: 150 questions, 120 minutes, +1, no negative marking.
- NMAT: 108 questions, 120 minutes, 36 per section with section timers as configured. The app reports practice raw points (+3 per correct, no negative marking), **not** the official NMAT scaled score.
- SNAP: retained four-section structure, 60 questions, 60 minutes, +1/−0.25.
- AI questions are requested in batches of five. Exact normalized question text is checked against the local fingerprint database across sessions and providers. Near-duplicates are not detected.
- The current generated/prefetched batch is not interrupted by an engine change; the selected engine applies to the next batch request.
- History, bookmarks, provider settings and repeat fingerprints remain in this browser's local storage. Clearing site data or using another browser/device will not carry them over.

## Important limitations

- AI-generated questions and answer keys can contain mistakes. Treat explanations as practice material and verify doubtful questions.
- Offline mode caches the app shell only. Generating questions requires internet access.
- GitHub Pages hosts static files only; it does not conceal API keys or provide a backend.
