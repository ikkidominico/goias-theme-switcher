<div align="center">

# 🌗 Goiás Theme Switcher

**A light/dark theme switcher with a Brazilian accent — built to practice global state management in React with the Context API.**

🇬🇧 English · [🇧🇷 Português](README.pt-BR.md)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-5-007FFF?logo=mui&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

</div>

---

## 📖 The story

Every app eventually needs to share a piece of state across components that don't talk to each other directly. A theme toggle is the classic example: a switch lives in the **header**, but the **page body** and **footer** all need to react to it.

I built this project to master that pattern with React's **Context API** — and gave it some personality along the way. Instead of a boring "Light / Dark" label, the screen shows **"Claridél"** and **"Escuridél"**: a playful nod to the accent from **Goiás**, the Brazilian state I'm from, where words get a characteristic *"-él"* ending. The footer adds the final touch: *Made with ❤ in Cork* — written while living in Ireland.

It's a small project with a clear purpose: **one source of truth, many consumers, zero prop drilling.**

## ✨ Features

- 🔀 **One-click theme toggle** using a Material UI `Switch` in the header
- 🌍 **Global theme state** shared via React Context — header, page and footer stay in sync
- 🎨 **Utility-first styling** with Tailwind CSS classes applied conditionally per theme
- 📱 **Responsive typography** that scales across 5 breakpoints (`text-5xl` → `text-9xl`)
- 🛡️ **Type-safe codebase** with TypeScript in `strict` mode and ESLint
- ⚡ **Fast dev experience** with Vite + SWC and Hot Module Replacement

## 🧠 How it works

```mermaid
flowchart TD
    A["App.tsx<br/>useState('light')<br/>toggleTheme()"] -->|ThemeContext.Provider| B[Home page]
    B --> C["Header<br/>MUI Switch → calls toggle"]
    B --> D["Main section<br/>Claridél / Escuridél"]
    B --> E["Footer"]
    C -. updates state .-> A
```

1. **`App.tsx`** owns the state (`light` | `dark`) and the function that flips it.
2. It exposes both through **`ThemeContext.Provider`** — the single source of truth.
3. **`Header`**, **`Home`** and **`Footer`** read the context with `useContext` and pick their Tailwind classes (`bg-white`/`bg-black`, `text-black`/`text-white`) based on the current theme.
4. When the user flips the switch, the state changes once and **every consumer re-renders automatically** — no props passed down the tree.

## 🛠️ Tech stack

| Layer | Technology | Why |
| --- | --- | --- |
| UI library | **React 18** | Component model + Context API for shared state |
| Language | **TypeScript 5** (strict) | Catch errors at compile time, self-documenting code |
| Build tool | **Vite 5** + **SWC** | Near-instant dev server and fast builds |
| Styling | **Tailwind CSS 3** | Rapid, consistent, responsive styling with utility classes |
| Components | **Material UI 5** | Accessible, production-ready `Switch` component |
| Typography | **Roboto** via Fontsource | Self-hosted font, no external requests |
| Code quality | **ESLint** + `typescript-eslint` + React Hooks rules | Enforce best practices and hook correctness |

## 📂 Project structure

```
src/
├── App.tsx                  # Theme state + Context Provider
├── main.tsx                 # Entry point, global styles and fonts
├── contexts/
│   └── ThemeContext.tsx     # Context definition and default value
├── pages/
│   └── Home/index.tsx       # Main screen that reacts to the theme
└── components/
    ├── Header/index.tsx     # Theme toggle (MUI Switch)
    └── Footer/index.tsx     # Themed footer
```

The code is organized by responsibility — **contexts**, **pages** and **reusable components** — a structure that scales naturally as new screens and features are added.

## 🚀 Getting started

**Prerequisites:** Node.js 18+ and Yarn (or npm).

```bash
# Clone the repository
git clone https://github.com/ikkidominico/goias-theme-switcher.git
cd goias-theme-switcher

# Install dependencies
yarn install

# Start the dev server
yarn dev
```

Open the URL shown in the terminal (by default `http://localhost:5173`).

### Available scripts

| Command | Description |
| --- | --- |
| `yarn dev` | Starts the development server with HMR |
| `yarn build` | Type-checks with `tsc` and builds for production |
| `yarn preview` | Serves the production build locally |
| `yarn lint` | Runs ESLint with zero-warning tolerance |

## 💡 What I learned

- How to **lift state up** and share it through **Context** instead of drilling props through every level
- How to **type a React Context** in TypeScript and provide safe default values
- How to combine **Tailwind CSS** with a **component library (MUI)** in the same project
- How to build **responsive layouts** with Tailwind breakpoints and `calc()`-based heights
- How to set up a modern front-end toolchain: **Vite + SWC + TypeScript strict + ESLint**

## 🗺️ Next steps

Ideas I'd implement to take this further:

- [ ] **Persist the user's choice** in `localStorage` so the theme survives a page reload
- [ ] **Respect the OS preference** with `prefers-color-scheme` on first visit
- [ ] Use Tailwind's native **`dark:` variant** to simplify conditional class logic
- [ ] Extract a **`useTheme()` custom hook** with a typed `'light' | 'dark'` union
- [ ] Sync the **MUI theme** with the app theme so components match the palette
- [ ] Add **unit tests** with Vitest + React Testing Library
- [ ] **Deploy** to Vercel/Netlify with a live demo link

## 👤 Author

**Luiz Henrique Dominico** — Front-end developer

[![GitHub](https://img.shields.io/badge/GitHub-ikkidominico-181717?logo=github)](https://github.com/ikkidominico)

## 📄 License

This project is licensed under the [MIT License](LICENSE).
