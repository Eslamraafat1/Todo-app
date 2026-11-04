<div align="center">

# Todo App

### A dashboard-style to-do app written in TypeScript

Create to-dos with a title, time, notes, a color and an optional checklist of timed tasks. A live clock sits next to them. It's plain DOM code typed with TypeScript, with no framework.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?logo=fontawesome&logoColor=white)](https://fontawesome.com)
[![Live on GitHub Pages](https://img.shields.io/badge/Live_on-GitHub_Pages-222222?logo=githubpages&logoColor=white)](https://eslamraafat1.github.io/Todo-app/)

**[Live demo](https://eslamraafat1.github.io/Todo-app/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Todo App dashboard on desktop: to-do cards, live clock and activity cards" width="100%">

</div>

<table>
  <tr>
    <td width="33%" rowspan="3"><img src="docs/screenshots/mobile.jpg" alt="Todo App on an iPhone 13 viewport"></td>
    <td width="67%"><img src="docs/screenshots/todo-details.jpg" alt="To-do details panel with a checklist of timed tasks"></td>
  </tr>
  <tr>
    <td align="center"><sub>To-do details with its task checklist</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/new-todo.jpg" alt="Add Todo form with title, time, content, color and extra items"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>"Create new todo" form</sub></td>
  </tr>
</table>

---

## Overview

A **practice project** from my 2023 front-end training. I built it to learn TypeScript on a real UI: typed data models (`Todo`, `TodoTasks`), typed DOM queries (`as HTMLInputElement`) and typed event handlers, all without a framework. The app ships with sample to-dos so the dashboard isn't empty on first load.

## Features

- **Two kinds of to-dos:**
  - To-dos **with a task list** show up as "Activity" cards with a colored edge and a count of tasks.
  - To-dos **without tasks** show up as compact event cards on the left.
- **Create a to-do** with a title, time, content and color, and add as many timed task items as you need.
- **Details panel:** click a card to see all its tasks, and tick tasks done or undone.
- **Edit and delete** a whole to-do, or edit and delete single task items.
- **Live clock:** the current time and date, updated every second.
- **Long titles and notes** are trimmed to 40 characters on the cards.
- **Validation:** the form alerts you if required fields are missing.
- **Responsive layout:** the two columns stack on mobile.

Data lives in memory only, so a page refresh resets the app to the sample to-dos.

## Tech stack

| Area | Tools |
| --- | --- |
| Language | TypeScript, compiled to `src/js/dist/index.js` |
| Markup / styles | HTML5, CSS3, animated SVG background |
| Icons | Font Awesome, Simple Line Icons (local copies) |
| Hosting | GitHub Pages |

## Project structure

```
Todo-app/
├── index.html            # layout, forms and details panel; loads src/js/dist/index.js
├── src/js/
│   ├── index.ts          # all app logic (types, rendering, events)
│   └── dist/index.js     # compiled JavaScript used by the page
├── style/                # style.css, Font Awesome and Simple Line Icons CSS
├── webfonts/ · fonts/    # icon fonts
├── assets/               # logo and favicon
├── tsconfig.json
└── docs/screenshots/
```

## Getting started

The compiled JavaScript is committed, so you can run the app without building anything:

```bash
git clone https://github.com/Eslamraafat1/Todo-app.git
cd Todo-app
npx serve .        # or open index.html in a browser
```

After you change `src/js/index.ts`, recompile it into `dist/`:

```bash
npx -p typescript tsc src/js/index.ts --outDir src/js/dist --target es2016 --removeComments
```

## Deployment

Hosted on **GitHub Pages** from the `master` branch: <https://eslamraafat1.github.io/Todo-app/>

---

## Author

**Eslam Raafat**, Front-End Developer (React · Next.js · TypeScript)

**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[GitHub](https://github.com/Eslamraafat1)** ·
**[Email](mailto:eslamraafat736@gmail.com)**
