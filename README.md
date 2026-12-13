# Todo List (`todo-react`)

An interactive **Todo List** web application built with **React**, **Vite**, **Bootstrap**, and **React-Bootstrap**, allowing users to add, edit, and delete tasks in a clean interface.

## Features

- **Add Tasks:** Enter a task in the input field and add it to the list.
- **Edit Tasks:** Update existing items in the list.
- **Delete Tasks:** Remove completed or unwanted items from the list.
- **Bootstrap UI:** Uses `Container`, `Row`, `Col`, `Button`, `InputGroup`, `FormControl`, and `ListGroup` from `react-bootstrap` along with `bootstrap/dist/css/bootstrap.min.css`.

## Tech Stack

- **React** (`^19.3.1`)
- **Vite** (`^8.4.0`)
- **Bootstrap** (`^5.3.9`) & **React-Bootstrap** (`^2.10.10`)
- **JavaScript (JSX)**

## Project Structure

```text
todo-react/
├── public/
├── src/
│   ├── assets/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js


## Getting Started

1. Navigate into the `todo-react` directory[span_25](start_span)[span_25](end_span):
   ```bash
   cd todo-react
# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and Oxlint's TypeScript related rules in your project.
