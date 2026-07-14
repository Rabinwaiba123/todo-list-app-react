# Todo List App

A clean React todo list built with Vite. Tasks can be added, edited, deleted, and cleared in one place, and both the task list and selected theme are saved in `localStorage` so they persist after refresh.

Live demo: https://todo-list-app-by-rabin.netlify.app/

## Features

- Add tasks with a simple form.
- Edit existing tasks inline.
- Delete individual tasks or clear the full list.
- See the current task count at a glance.
- Switch between six built-in themes.
- Persist tasks and theme selection in the browser.

## Tech Stack

- React 19
- Vite
- Plain CSS
- Bootstrap Icons via CDN import

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

Open the local URL shown in the terminal, usually `http://localhost:5173`.

### Create a production build

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

### Lint the project

```bash
npm run lint
```

## Project Structure

```text
src/
	App.jsx          Main application state and task logic
	App.css          App-specific styling
	index.css        Global styles and icon import
	main.jsx         React entry point
	components/
		Header.jsx     App header and theme selector
		AddTask.jsx    Task input form
		ShowTask.jsx   Task list, edit, delete, and clear actions
```

## Notes

- Tasks are stored in the browser using `localStorage`.
- Theme changes are also persisted, so the selected theme stays active after reload.
- Task input is limited to 25 characters in the form.
