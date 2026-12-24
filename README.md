# NutriVision - Frontend

Upload a photo of a food label and get a short AI summary of its ingredients, allergens and additives.

**Live demo:** https://ingredienthealthcheck.netlify.app

> The analysis is written by AI and can be wrong. It is not medical advice. If you have an allergy or a health condition, check the label itself.

This is the React page. The API is in [HealthCheck_Backend](https://github.com/subhasis-kalia-dev/HealthCheck_Backend).

## How it works

1. You choose a photo of a food label.
2. The backend reads the text with Google Cloud Vision.
3. OpenAI turns the text into a short summary, shown on the page.

## Run locally

Needs Node.js 20.19+ or 22.12+.

```bash
git clone https://github.com/subhasis-kalia-dev/HealthCheck_FrontEnd.git
cd HealthCheck_FrontEnd
npm install
npm run dev
```

Then open the address it prints, usually http://localhost:5173.

The page uses the deployed backend. To use a local one, change `BACKEND_URL` at the top of `src/App.jsx` to `http://localhost:8000`.

## Built with

React, Vite, Netlify
