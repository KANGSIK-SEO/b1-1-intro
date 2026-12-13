# Seo Kangsik Portfolio (B1-1)

A responsive portfolio website built with pure HTML / CSS / JavaScript only. (No external libraries)

- **Deployed URL:** https://kangsik-seo.github.io/b1-1-intro/
- **Repository:** https://github.com/KANGSIK-SEO/b1-1-intro

## Tech Stack
HTML5 (semantic tags) · CSS3 (variables, Flexbox, Grid, media queries) · JavaScript ES6+ (fetch/async-await, IntersectionObserver, localStorage) · GitHub API · GitHub Pages

## Folder Structure
```
index.html      Main page
css/style.css   Styles (CSS variables, dark mode [data-theme="dark"])
js/main.js      Behavior (loaded with defer)
images/         Images
screenshots/    Result screenshots
```

## Features
- Hero / About / Skills / Projects / Contact / Footer sections, anchor navigation
- Responsive (mobile-first, 768px tablet · 1024px desktop breakpoints), mobile hamburger menu
- Dark mode toggle (saved to localStorage; falls back to the system `prefers-color-scheme` setting when no saved value exists)
- Smooth scrolling, scroll-to-top button, scroll animations, hero typing effect
- Renders the repository list via the GitHub API: loading / success / error (retry button, 403 rate-limit notice) / empty states, with per-language filtering
- Contact form validation (required fields, email format, message of 10+ characters, inline error messages next to fields, success message — a demo that does not actually send anything)

## Default Config Values (top of js/main.js)
| Item | Value |
|---|---|
| Nav background change | after scrolling 60px+ |
| Scroll-to-top button shown | after scrolling 300px+ |
| Intersection Observer threshold | 0.2 |

## Event → State → Render Flow
1. **Dark mode:** toggle click → `themeState.current` changes → `renderTheme()` updates `data-theme`
2. **Projects:** page load/retry click → `projectsState.status` (loading/success/error/empty) → `renderProjects()`
3. **Form:** input/submit → `formState.errors` → `renderFieldError()` shows/hides the error
4. **Filter:** filter button click → `projectsState.filter` → `renderProjects()`

## Screenshots
| Desktop | Mobile | Dark mode |
|---|---|---|
| ![desktop](screenshots/desktop.png) | ![mobile](screenshots/mobile.png) | ![dark](screenshots/dark.png) |

## Running Locally
Open the folder in VS Code and run `index.html` with Live Server.
