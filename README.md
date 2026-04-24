# Experiment 3 - Multi-Page React App with React Router

This project extends Experiment 2 by adding one more related page and integrating React Router navigation between pages.

## Live Deployment Naming Format

When deploying (for example on Vercel), use this exact format from the guide:

uid-experiment-part-name.vercel.app

Example:

23bcs123-exp3-rishi.vercel.app

## Tech Stack

- React (Vite)
- React Router (`react-router-dom`)
- Bootstrap (grid/layout)
- Material UI (AppBar, Buttons, Cards, Typography)

## Project Structure

src/
├── components/
│   ├── Navbar.jsx
│   ├── Footer.jsx
│   ├── HeroSection.jsx
│   └── CardComponent.jsx
├── pages/
│   ├── Home.jsx
│   └── Pricing.jsx
├── App.jsx
├── main.jsx
└── index.css

## Routes

- `/` -> Home page
- `/pricing` -> Pricing page

## Setup

1. Install dependencies:

npm install

2. Run development server:

npm run dev

3. Build production bundle:

npm run build

## UI Highlights

- Consistent visual design with Experiment 2
- Clean modern layout and responsive behavior (mobile + desktop)
- Product landing page theme extended with a related Pricing page
- Navigation between pages using React Router
- Uses both Bootstrap and MUI components
