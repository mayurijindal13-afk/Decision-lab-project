# Decision Lab (frontend)
React + Vite + Tailwind + React Router + Recharts. No backend: saved comparisons live in the browser's localStorage.

    npm install
    npm run dev      # http://localhost:5173

- Demo data is illustrative: edit `src/lib/data.js`.
- Scoring logic: `src/lib/engine.js` (min-max normalisation, weighted sum, ranking).
- Saved history: `src/lib/storage.js`.
