# What You Need to Grow

Interactive static web tool to help aspiring creators map their starting point, skills and experiences, content opportunities, monetization options, and a practical first-week plan.


## Run locally
- Open `index.html` in a browser, or use a local server (for example VS Code Live Server).
- All answers and recommendation logic run locally in the browser. No backend or database is used.


## Included
- 5-step questionnaire with Back/Next navigation and progress indicator
- Skill and interest mapping across 16 categories and selectable subskills
- Experience prompts, content format/resource preferences, audience, challenges, goals, optional income target
- Personalized result sections: Creator Profile, Skill Mapping, Content Opportunity, Monetization Journey, Content Strategy, 7-Day Action Plan
- Download TXT and JSON; Print / Save as PDF
- Restart questionnaire
- Responsive styling for mobile and desktop


## Deploy to GitHub Pages
1. Create a GitHub repository (example: `what-you-need-to-grow`).
2. Upload `index.html` and `README.md` to the repository root. You may also upload this whole project folder.
3. Open the repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for deployment. GitHub Pages will display the public URL (usually `https://USERNAME.github.io/REPOSITORY/`).


## Edit the questionnaire
- Questions and step structure are in `steps` in `index.html`.
- Skill categories and subskills are in `skillMap`.
- Recommendation logic is in `buildAnalysis()` and result presentation/download output is in `makeResult()` and `toText()`.

## Privacy
No user answers are transmitted to a server. This version has no analytics or backend. The Google Fonts stylesheet requires an internet connection; system fonts are used as fallback if it cannot load.

## Required fields
The questionnaire now marks required fields with **WAJIB DIISI**. Users cannot proceed to the next step until required answers are provided. On the Skill & Experience step, selecting at least one skill **or** writing an experience is required. The result page (and its TXT/JSON downloads and print/PDF action) is only available after all required steps are completed.
