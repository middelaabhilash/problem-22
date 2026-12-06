# Coding Ninjas Landing Page Challenge

This project is a small Express.js application that serves a single landing page for a Coding Ninjas-themed homepage.

## Problem Statement

Build a web application that:

- starts an Express server
- serves the home page when a user visits `/`
- loads the HTML content from `src/views/index.html`
- displays a simple promotional landing page with a heading, CTA button, and image

The goal is to understand how to:

- wire up Express routes
- connect a controller to a route
- serve static HTML files using `res.sendFile()`

## Project Structure

```text
.
├── index.js
├── server.js
├── package.json
├── src/
│   ├── controllers/
│   │   └── product.controller.js
│   └── views/
│       └── index.html
├── upload_project.js
└── README.md
```

## File Responsibilities

- `index.js` creates the Express app and maps `/` to the controller.
- `src/controllers/product.controller.js` contains the route handler for the homepage.
- `src/views/index.html` contains the landing page HTML and styling.
- `server.js` starts the server on port `3000`.
- `upload_project.js` is a helper script used for submission packaging and should not be changed unless explicitly needed.

## How to Run

1. Install dependencies:

```bash
npm install
```

2. Start the server:

```bash
npm start
```

3. Open your browser and visit:

```text
http://localhost:3000/
```

## Expected Output

When the app runs correctly, the browser should show a landing page similar to a Coding Ninjas promotional home section with:

- a white heading text
- an orange main headline
- a red CTA button that links to the Coding Ninjas website
- a large image on the right side

## Notes

This challenge is meant to be beginner-friendly and focuses on Express routing and serving HTML pages. The main task is to make sure the homepage is rendered properly when the user opens the root URL.
