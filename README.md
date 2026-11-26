# 🎬 Movie App – TMDB API

A single-page web app to discover movies: trending titles, categories, search and movie details, powered by [The Movie Database (TMDB) API](https://developer.themoviedb.org/).

## ✨ Features
- Trending movies of the day in an interactive carousel (Swiper).
- Browse movies by category (genre).
- Search movies by title.
- Movie detail view.
- Client-side routing with URL hashes (`#trends`, `#search=`, `#category=`, `#movie=`), so every view has its own URL and works with the browser's back button.

## 🛠️ Tech stack
- JavaScript (ES6+, async/await)
- Axios (preconfigured instance with base URL and query params)
- Swiper.js
- HTML5 · CSS3

## 📁 Project structure
```
public/
├── index.html
├── css/styles.css
└── src/
    ├── main.js        # API calls and rendering
    ├── navigation.js  # Hash-based router
    ├── nodes.js       # DOM references
    └── design.js      # UI behavior
```

## 🚀 Run locally
1. Clone the repository.
2. Get a free API key at [TMDB](https://www.themoviedb.org/settings/api).
3. Create `public/src/private.js` (already ignored by Git) with:
   ```js
   const API_KEY = 'your_api_key';
   ```
4. Open `public/index.html` in your browser (or use Live Server).

## 📚 What I learned
- Consuming a REST API with multiple endpoints and query parameters.
- Building a simple SPA router without frameworks.
- Keeping secrets out of version control with `.gitignore`.

## 👩‍💻 Author
**Victoria Nieto** – [GitHub](https://github.com/mariavnn) · [LinkedIn](https://www.linkedin.com/in/victoria-nieto-859aa3289)
