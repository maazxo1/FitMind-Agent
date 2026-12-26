# FitMind client

The React app for [FitMind](../README.md): sign-up, the chat and the trainer's review page. It is built with Vite, React 19 and TypeScript.

```bash
npm install
npm run dev      # http://localhost:5173, expects the Worker on :8787
npm run build    # writes to ../public, which the Worker serves
```

Pages are in `src/pages`: `Onboarding.tsx`, `Chat.tsx` and `Admin.tsx`.
