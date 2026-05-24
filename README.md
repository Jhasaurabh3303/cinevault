# CineVault — Movie Finder App

A modern, Netflix-style movie finder app built with React + Vite, powered by the OMDb API.

## Features

- 🔍 Real-time search with debouncing
- 🎬 Movie cards with hover animations
- 📋 Full details modal (plot, cast, ratings, box office)
- ❤️ Favorites system with localStorage persistence
- 📄 Pagination (10 results per page)
- 💀 Skeleton loading states
- ⚠️ Error handling
- 📱 Fully responsive layout

## Setup

### 1. Install dependencies

```bash
npm install
```

### 2. OMDb API Key

The app uses a free OMDb API key (`b9bd48a6`) included in the source.
For production, get your own free key at https://www.omdbapi.com/apikey.aspx and replace `b9bd48a6` in:
- `src/pages/Home.jsx`
- `src/components/MovieModal.jsx`

### 3. Run development server

```bash
npm run dev
```

### 4. Build for production

```bash
npm run build
npm run preview
```

## Tech Stack

- **React 18** — UI framework
- **Vite 5** — Build tool & dev server
- **React Router DOM 6** — Client-side routing
- **Axios** — HTTP requests to OMDb API
- **Tailwind CSS 3** — Utility-first styling
- **Google Fonts** — Bebas Neue + DM Sans

## Project Structure

```
src/
├── components/
│   ├── Navbar.jsx       # Fixed navigation with scroll blur
│   ├── SearchBar.jsx    # Real-time search input
│   ├── MovieCard.jsx    # Poster card with hover effects
│   └── MovieModal.jsx   # Full movie details modal
├── pages/
│   ├── Home.jsx         # Search + results + pagination
│   └── Favorites.jsx    # Saved movies collection
├── App.jsx              # Router setup
├── main.jsx             # React entry point
└── index.css            # Global styles + Tailwind
```
