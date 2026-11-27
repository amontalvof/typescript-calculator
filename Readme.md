# 🧮 TypeScript Calculator

A calculator app built with vanilla TypeScript, with no framework. It's organized into small modules for state, helpers and event listeners, and bundled with Webpack.

**Live demo:** [amontalvof.github.io/typescript-calculator](https://amontalvof.github.io/typescript-calculator/)

## Tech stack

- TypeScript
- HTML5 + CSS3 (CSS Grid)
- Webpack + ts-loader
- Deployed on GitHub Pages

## Features

- Addition, subtraction, multiplication and division
- Chained operations
- Delete (DEL) and all-clear (AC)
- Display shows the previous operand and the current one, with thousands separators

## Project structure

```
src
├── index.ts
├── modules
│   ├── state.ts      # calculator state
│   ├── helpers       # appendNumber, chooseOperation, compute, updateDisplay...
│   └── listeners     # one listener per button group
└── styles.css
```

## Getting started

```bash
npm install
npm start        # dev server
npm run build    # production build into /docs (GitHub Pages)
```

## Author

**Andy Montalvo** — [Portfolio](https://andymontalvowd-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/andy-montalvo-6a9a37148) · [GitHub](https://github.com/amontalvof)
