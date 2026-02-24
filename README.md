# Travel List

A small React app for creating and managing a travel packing list. This project provides a simple UI to add travel items, mark them as packed, and view basic packing statistics.

**Status:** Prototype / Learning project

**Built with:** React, Create React App

---

**Features**

- Add and remove travel items
- Mark items as packed/unpacked
- View packing statistics (total items, packed count, percent packed)
- Simple, component-based structure for easy learning and extension

---

**Prerequisites**

- Node.js (LTS recommended, e.g., v16 or v18)
- npm (bundled with Node) or Yarn

---

**Getting Started**

1. Clone the repository or copy the project files into a folder.

2. Install dependencies:

```bash
npm install
# or
# yarn install
```

3. Run the development server (opens at http://localhost:3000 by default):

```bash
npm start
# or
# yarn start
```

4. Build for production:

```bash
npm run build
# or
# yarn build
```

5. Run tests:

```bash
npm test
# or
# yarn test
```

---

**Available Scripts (from `package.json`)**

- `start` — Runs the app in development mode using `react-scripts start`.
- `build` — Bundles the app for production using `react-scripts build`.
- `test` — Starts the test runner.
- `eject` — Ejects the Create React App configuration (irreversible).

---

**Project Structure (important files)**

- public/
  - index.html
  - manifest.json
  - robots.txt
- src/
  - index.js — App entry point
  - index.css — Global styles
  - Components/
    - App.js — Main app container
    - Form.js — Form for adding items
    - Item.js — Single item component
    - Logo.js — App logo / header
    - PackingList.js — List of items and controls
    - Stats.js — Packing statistics view

---

**Component Responsibilities**

- App.js: Manages state for the list of travel items and coordinates other components.
- Form.js: Controlled form to add new items (name, quantity, etc.).
- Item.js: Displays an individual item with controls to toggle packed state or remove it.
- PackingList.js: Renders the collection of items and per-item controls.
- Stats.js: Calculates and displays summary info (total items, packed count, percent).
- Logo.js: Simple branding/header component.

---

**Development Notes & Tips**

- The project uses Create React App; most scripts and tooling are provided by it.
- State is likely managed in `App.js` and passed down to children as props. Consider lifting state to a context if the app grows.
- To add TypeScript, follow CRA migration guides or create a new CRA TypeScript project and migrate files.

---

**Contributing**

Contributions are welcome. Suggested workflow:

- Fork the repository
- Create a feature branch: `git checkout -b feat/your-feature`
- Make changes and add tests if appropriate
- Submit a pull request with descriptions of changes

---

**Troubleshooting**

- "Port 3000 already in use" — either stop the process using that port or run `set PORT=3001 && npm start` (PowerShell: `$env:PORT=3001; npm start`).
- If dependencies fail to install, delete `node_modules` and `package-lock.json` (or `yarn.lock`) and retry `npm install`.

---

**License**

This project is provided as-is. Add a license you prefer (MIT recommended):

```
MIT License

Copyright (c) 2026 <Your Name>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

[...standard MIT text...]
```

---

**Where to look next**

- Edit `src/Components/Stats.js` to customize statistics behavior or add comparisons.
- Improve styling in `src/index.css` or migrate styles to CSS modules.

If you want, I can:

- add a short demo GIF or screenshot section,
- convert the README to include badges (build/test), or
- add a `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`.

---
