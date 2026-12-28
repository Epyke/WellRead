# WellRead

Mobile app for keeping track of your reading: browse books, follow your progress and keep your favourites. Built with Ionic and Angular, with an interface in Portuguese.

<p align="center"><img src="docs/screenshots/demo.gif" width="280" alt="WellRead demo"></p>

## Features

- Browse page with popular, recent and recommended carousels
- Library with reading progress and personal score for each book
- Book page with global and personal ratings, publisher, genre and synopsis
- Favourites, toggled from the book page
- Bottom sheet for editing reading status, page and score
- Reader profile page

This is a front-end prototype. The books come from an in-memory service (`src/app/services/books.ts`), so nothing is saved between sessions, and the inputs of the search bar, status tabs and edit form are not wired up yet.

## Screenshots

| Browse | Library | Edit | Details | Favourites |
| :-: | :-: | :-: | :-: | :-: |
| <img src="docs/screenshots/browse.png" width="160" alt="Browse"> | <img src="docs/screenshots/library.png" width="160" alt="Library"> | <img src="docs/screenshots/edit.png" width="160" alt="Edit sheet"> | <img src="docs/screenshots/details.png" width="160" alt="Book details"> | <img src="docs/screenshots/favorites.png" width="160" alt="Favourites"> |

## Tech stack

Ionic 8 · Angular 20 (standalone components) · TypeScript · Capacitor 8 · Swiper

## Getting started

Requires Node.js 22.

```bash
git clone https://github.com/Epyke/WellRead.git
cd WellRead
npm ci
npx ng serve --port 8100
```

Open `http://localhost:8100` and use the browser's device mode for a phone-sized view. The theme is designed for a system set to dark mode.
