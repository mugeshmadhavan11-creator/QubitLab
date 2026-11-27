# Qubit Lab

A responsive front-end prototype for an AI-based interactive quantum algorithm learning platform. Built with plain HTML, CSS and JavaScript so it can be opened and edited in VS Code without a framework.

## Features

- Login and registration demo (browser-local storage)
- Dashboard with lesson progress and quiz score
- Six structured learning modules
- Algorithm library with concept summaries
- One-qubit circuit simulator with H, X, Z and S gate controls
- Knowledge-check quiz with scoring
- Local concept assistant with predefined explanations
- Settings: dark/light/system theme, accent colours, text size and reduced motion
- Responsive sidebar and mobile layout

## Run in VS Code

1. Extract `qubit-lab.zip`.
2. Open the extracted `qubit-lab` folder in VS Code (`File → Open Folder`).
3. Install the **Live Server** extension by Ritwick Dey (optional but recommended).
4. Right-click `index.html` and choose **Open with Live Server**.
5. The website opens in your browser. You can also open `index.html` directly, but Live Server gives a better development workflow.

## First use

1. Select **Create an account** on the sign-in screen.
2. Enter a name, email and password (minimum six characters).
3. Sign in with those same details on later visits.

This is a front-end demonstration. It stores demo credentials and progress in the browser's `localStorage`. Do not use real or reused passwords. This is not secure production authentication.

## Important project limitations

- The assistant is a predefined local demo, not a real AI model. To add an actual AI assistant, create a backend service and call an AI API from the server. Never place a private API key in browser JavaScript.
- The quantum lab is an educational single-qubit simulator. It demonstrates basic state changes and measurement probabilities; it is not a full quantum SDK or multi-qubit simulator. The S gate is included as a conceptual phase operation, but the simplified real-amplitude display does not represent complex phase.
- For a production deployment, implement server-side authentication, password hashing, database storage, input validation, HTTPS and appropriate privacy controls.

## Folder structure

```text
qubit-lab/
├── index.html
├── README.md
├── css/
│   └── style.css
└── js/
    └── app.js
```
