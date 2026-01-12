# Student Tracker App

A web application to help students manage their coursework, assignments, and grades efficiently.

## Project Team

**Team Name:** Code Trackers

**Team Members:**
- Noah Manaigre
- Muniru Adam
- Kaeden Barta

## Project Description

The Student Tracker App is designed to help students organize their academic life by providing tools to track courses, assignments, and grades in one centralized platform. Students can add courses, create assignments with due dates, record grades, and monitor their overall academic performance.

## User Stories

1. As a student, I want to add my courses with their details (name, code, credits), so that I can keep track of all my enrolled classes in one place.

2. As a student, I want to add assignments for each course with due dates, so that I can manage my workload and never miss a deadline.

3. As a student, I want to record and view my grades for each assignment, so that I can monitor my academic performance throughout the semester.

4. As a student, I want to see my overall GPA calculated automatically, so that I can understand my cumulative academic standing.

5. As a student, I want to view upcoming assignments sorted by due date, so that I can prioritize my work effectively.

## Tech Stack

- **Frontend:** React with TypeScript
- **Build Tool:** Vite
- **Styling:** CSS

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm

### Installation

1. Clone the repository
```bash
git clone https://github.com/madam31-rrc/Sprint_Try.git
cd Sprint_T
```

2. Install dependencies
```bash
npm install
```

3. Run the development server
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173/`

## Development

This project is being developed as part of a sprint-based workflow with systematic task completion and Git workflow practices.



# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```
