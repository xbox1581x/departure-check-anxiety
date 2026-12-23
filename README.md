# departure-check-anxiety

# Outing Check

A minimalist, single-file pre-departure checklist web app designed to reduce post-exit checking anxiety and cognitive load. Built for deployment on GitHub Pages and pinning to the iPhone Home Screen.

## Design Goals

- **Low cognitive load:** High-contrast visual states, clear progress indicators, and no distracting background imagery or decorative clutter.
- **Verifiable calm:** Displays a prominent completion banner with a timestamp after all items are confirmed, plus a history log inside the settings modal.
- **Safe customization:** Item reordering uses explicit **Up (`↑`) / Down (`↓`)** buttons inside the settings modal rather than drag-and-drop on the main screen, preventing accidental layout shifts while rushing out.
- **Local-first privacy:** All state is persisted locally in the browser via `localStorage` with no backend, login, or tracking.

## Features

- **Checklist & feedback:** Tap cards to toggle checked states with immediate color feedback and highlight unchecked items when completing.
- **Completion timestamps & history:** Records completion time and keeps up to 10 recent entries (`MAX_HISTORY`).
- **Settings modal (gear icon):**
  - Add, reorder (**Up / Down** buttons, disabled at boundaries), and delete checklist items.
  - Inspect recent completion history.
  - Export/import state as JSON (`localStorage` backup & restore).
- **Reset flow:** Clears check states and the active completion banner for the next trip while preserving history.

## Deployment (GitHub Pages)

1. Place the standalone `index.html` at the repository root (`/`).
2. Commit and push to `main`.
3. In GitHub, open **Settings → Pages**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Open `https://<username>.github.io/<repo>/` in Safari on iPhone and tap **Share → Add to Home Screen**.

## Notes & Limitations

- `localStorage` is scoped per origin (`*.github.io` vs. Codespaces/localhost), so use the JSON backup/restore controls when migrating.
- Changing the Home Screen icon dynamically from inside the web app is not supported on iOS; icon changes require updating HTML metadata and re-adding to the Home Screen.
- This tool is a practical support aid, not a medical device or clinical treatment.

## Disclaimer

Use this application at your own risk. It is provided "as is" without warranty of any kind. The author shall not be held liable for any damages, losses, or issues arising from the use or inability to use this software.

## License

Add your preferred license (e.g., MIT) before sharing publicly.
