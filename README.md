# MBA Practice PWA — Web-sourced question bank release

A static, client-side PWA for discovering, importing and practising publicly accessible MBA entrance questions and PYQs for MAH MBA CET, NMAT and SNAP. No AI API key is required for practice in this release.

## Deploy with GitHub Pages

1. Create or open your GitHub repository.
2. Upload the **contents** of this folder to the repository root (so `index.html` is at the root).
3. Open **Settings → Pages**. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
4. Open the generated `https://<username>.github.io/<repository>/` URL after deployment.
5. On iPhone, open that URL in Safari → Share → Add to Home Screen.

Keep asset paths relative (`./...`) as supplied. Do not open `index.html` directly from Files; service workers require HTTPS or localhost.

## Question discovery and import

- Select an exam, open **Question Discovery**, and search the web by exam, PYQ and optional topic.
- Curated starting points are provided for CAT, SNAP, NMAT and MAH MBA CET.
- Search opens Google or the selected source in a new browser tab. This static GitHub Pages app does **not** crawl, scrape or automatically download third-party websites; browser CORS, website terms and copyright restrictions prevent reliable/appropriate universal scraping.
- Add questions manually using the import form. Record the source URL, exam year and source type (PYQ, memory-based, sample or practice).
- Questions are stored locally in the browser. The app checks normalized question text (Unicode normalization, lowercasing, punctuation/whitespace normalization) against previously imported questions and its fingerprint database to reject exact duplicates. Semantic/near-duplicate questions are not automatically detected.
- The Question Bank page lets you review and remove imported questions.

## Practice behavior

- Practice uses only questions already imported into the local question bank. It does not call Gemini, Groq, OpenRouter or another API.
- A section with no imported questions will show a message directing you to Question Discovery. A full exam simulation requires enough imported questions in every section to complete the configured exam.
- MAH MBA CET: 150 questions, 120 minutes, +1, no negative marking (app configuration).
- NMAT: 108 questions, 120 minutes, 36 per section with section timers as configured. The app reports practice raw points (+3 per correct, no negative marking), **not** the official NMAT scaled score.
- SNAP: retained four-section structure, 60 questions, 60 minutes, +1/−0.25.
- History, bookmarks, question bank and duplicate fingerprints remain in this browser's local storage. Clearing site data or using another browser/device will not carry them over.

## Sources and copyright

Source links are discovery aids, not an endorsement or guarantee that every question on a third-party site is official or accurate. CAT papers found on preparation websites may be memory-based or reconstructed; verify their status. GMAC does not release a conventional public NMAT past-paper archive; official past questions are available through its official guide/practice products. For third-party content, import only material you are legally permitted to store and reuse. If a source prohibits reproduction, keep its link and practise on that source's own website instead.

## Limitations

- The app does not automatically extract questions from PDFs or websites yet; use the in-app import form.
- Exact duplicate detection does not identify paraphrases or near-duplicates.
- Answer keys and solutions from third-party sources may be incorrect; verify doubtful answers.
- Offline use works only for questions already imported on that device and the cached app shell. Web search requires internet.
- GitHub Pages is static hosting; question data stays in each browser's local storage and is not automatically shared between devices.
