# Archived React Frontend

This repository contains a compressed React/Vite frontend project in `gemini_ui.zip`. The archive is preserved as uploaded; the repository does not include an extracted working tree.

## Technology

- React 18
- Vite
- ESLint

## Setup and usage

1. Extract `gemini_ui.zip` into a separate local folder.
2. Open the extracted `frontendpro/frontend` directory.
3. Install packages and start the development server:

```powershell
npm ci
npm run dev
```

The Vite URL is printed in the terminal. The archive also contains `node_modules`; reinstalling from the package lockfile is recommended instead of relying on archived dependencies.

To check the extracted project, run `npm run lint` or `npm run build` from `frontendpro/frontend`.
