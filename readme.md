# Loopstudios Landing Page

A responsive landing page built to showcase Tailwind CSS layout, component styling, responsive imagery, and mobile navigation.

## Features

- Mobile-first responsive layout
- Full-screen mobile menu with accessible ARIA state
- Responsive image loading with `picture` and desktop/mobile assets
- Reusable Tailwind component classes for buttons, nav links, cards, and social links
- Polished hover and focus states
- Semantic HTML structure with improved metadata

## Tech Stack

- HTML
- Tailwind CSS
- Vanilla JavaScript

## Usage

Install dependencies:

```bash
npm install
```

Build the stylesheet:

```bash
npm run build
```

Watch Tailwind changes during development:

```bash
npm run watch
```

Open `index.html` in a browser to view the page.

## Deploy On GitHub Pages

This project is ready to deploy as a static site from the repository root.

1. Push the project to a GitHub repository.
2. Open the repository on GitHub.
3. Go to `Settings` -> `Pages`.
4. Under `Build and deployment`, set `Source` to `Deploy from a branch`.
5. Choose the `main` branch and `/ (root)` folder.
6. Click `Save`.

GitHub Pages will serve `index.html` and the compiled `css/style.css` directly.

Before pushing new changes, run:

```bash
npm run build
```
