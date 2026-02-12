# Spelling Game (Starter)

This repository contains a simple web-based spelling game scaffold following the workflow in your diagram: Register → Level Select → Game → Export results.

Quick start

1. Open the folder in VS Code and use Live Server OR run:

```powershell
cd "C:\Users\AdminPC\Desktop\Main.Project"
npm run start
# then open http://localhost:8000
```

Files added

- `index.html` — UI: registration, level select, game, results
- `styles.css` — custom styles
- `src/js/game.js` — game logic (uses SpeechSynthesis to speak words)
- `data/wordbank.json` — words per difficulty
- `package.json` — start script (uses `npx http-server`)

Notes on integration

- Exported CSV can be opened in Excel. For Google Sheets integration, you can implement a POST to a Google Apps Script or use the Sheets API.
- Local records are saved to `localStorage`. You can later sync these to a backend or upload CSV files to your database.

Next steps I can take

- Add persistence to cloud (Google Sheets or simple Node/Express API).
- Add per-student dashboard and summary.
- Improve UI and add audio playback controls and time limits.
