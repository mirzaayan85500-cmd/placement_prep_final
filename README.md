# PlacePrep – Beyond the Rumour Mill

A phone-frame MVP for campus placement preparation. Built with HTML5, CSS3 and vanilla JavaScript. Built for a Design Thinking project.

## Folder structure
```
placeprep/
├── index.html         Home dashboard
├── companies.html     Company Hub (search + filter)
├── experiences.html   Interview experiences + share form
├── roadmaps.html      Preparation roadmaps + progress tracking
├── questions.html     Question bank (search + category filter)
├── css/style.css      All styles (design tokens at the top)
└── js/
    ├── data.js        Sample data (companies, stories, reviews, roadmaps, questions)
    └── app.js         Phone frame, navigation, trust labels, localStorage, page logic
```

## Run locally
Open `index.html` in a browser. No install needed. Or run `python -m http.server` in this folder and visit http://localhost:8000.

## Publish on GitHub Pages
1. Create a repository and upload everything inside `placeprep/` to the repo root.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / root.
3. Your site will appear at `https://<username>.github.io/<repo>/`.

## Features
- Home dashboard: welcome, progress, quick navigation, featured companies, recent stories, sample reviews.
- Company Hub: 7 sample profiles with roles, eligibility, process, skills, rounds and tips.
- Interview Experiences: browse, filter, mark helpful, submit with validation.
- Roadmaps: 8 tracks, checkable topics, progress shown on Home.
- Question Bank: 19 sample questions, search and 5 categories.
- Trust system: Verified / Community Submitted / Needs Review, plus source and last-updated on each item.
- Toolbar (desktop): Responsive View, Reset Demo, Project Info. On a phone the frame is removed automatically.

## Important honesty notes
- All data is illustrative, not factual. No sample item is labelled **Verified**.
- No login and no backend. Data stays in the browser's localStorage.

## Known limitations
- Submissions and votes are per-browser; nobody else can see them.
- No admin verification tool yet, so "Verified" can't be assigned.
- Not tested on every browser and device.

## Future improvements
- Backend with Firebase (Auth + Firestore) or Python Flask + SQLite.
- Real student login with college email.
- Admin dashboard to verify submissions and attach sources.
- Report/flag button, upvote integrity, and last-updated tracking per item.
