Memory Core v1.1 Search + Quick Capture + ChatGPT Rules

Files:
- index.html
- style.css
- app.js

What's new:
1) Refined, more prominent Google-inspired search bar (existing search logic retained).
2) Quick Record: optional title + free-text memo, stored as a regular record in localStorage.
3) Library button exports a ChatGPT conversation-organizing instruction file.
   Load that text file in ChatGPT, then say "Memory Core保存" to ask ChatGPT to summarize the available conversation into import-ready JSON.

Important:
- No direct ChatGPT integration or automatic sync is included. File-based manual transfer is used.
- Storage remains browser localStorage using the existing key memory-core-v1-records.
- Back up your data before replacing files or clearing browser data.
- Replace all three existing files in your GitHub repository with these files, then commit.
