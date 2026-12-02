<p align="center">
  <img src="docs/readme/logo.png" alt="ZotMunch logo: the anteater mascot next to the ZotMunch wordmark" width="420">
</p>

<h3 align="center"><em>Discover your next favorite bite.</em></h3>

<p align="center">
  <a href="https://zot-munch.vercel.app"><b>🍽&nbsp; Try it live → zot-munch.vercel.app</b></a>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white">
  <img alt="Vercel" src="https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white">
</p>

---

## What is ZotMunch?

ZotMunch is a **dish-first food discovery app for UCI**. Instead of rating whole restaurants, it shows real dishes from places
near campus, with photos, prices and reviews posted by other Anteaters, so you can decide what to eat in seconds.

## Who it's for

- **The UCI community**: students, faculty and staff who can't decide what to eat.
- **People with needs to match**: dietary preferences, allergies, taste and budget.
- **Food explorers**: people who like trying local spots and sharing what they found.

## Problems we solve

Restaurant apps tell you *where* to go, not *what to order*. ZotMunch closes that gap.

| Problem | How ZotMunch helps |
| --- | --- |
| A 4-star restaurant can still have a bad dish. | Every post is one dish, with its photo, price and student reviews. |
| Choosing what to eat takes too long. | Swipe through dishes quickly, or let **Pick for me** choose. |
| Groups can't agree where to eat. | **Shared lists** let friends save and choose dishes together. |

## Core features

### 1. Swipe & Feed
Swipe left to skip, right to save. Or scroll the Feed, sort by most saved, price or newest, and search by dish, restaurant or poster.

### 2. Smart filters
Dishes with your allergens never show up. Dishes that match your diet and sit closer to you come first, and you can filter by
cuisine, food type, flavor, meal time, budget and distance.

<table align="center">
  <tr>
    <td align="center"><img src="docs/readme/swipe.jpg" alt="Swipe: one dish card with its photo, price and tags" width="240"><br><sub>Swipe</sub></td>
    <td align="center"><img src="docs/readme/feed.jpg" alt="Feed: dish posts with search, Sort and Filters" width="240"><br><sub>Feed</sub></td>
    <td align="center"><img src="docs/readme/filters.jpg" alt="Filters: cuisine, food type, flavor and meal time chips" width="240"><br><sub>Filters</sub></td>
  </tr>
</table>

### 3. Dish pages & reviews
Each dish has photos, price, tags, an average rating and reviews from other students, plus one-tap directions.

### 4. Post a dish
Snap a photo, pick the restaurant, rate it and write a short review. Every post is checked automatically, so only real food gets published.

<table align="center">
  <tr>
    <td align="center"><img src="docs/readme/dish.jpg" alt="Dish page: photo, price, restaurant, directions and Want it" width="240"><br><sub>Dish page</sub></td>
    <td align="center"><img src="docs/readme/post.jpg" alt="Post a dish: photos, dish name, restaurant, price and rating" width="240"><br><sub>Post a dish</sub></td>
  </tr>
</table>

### 5. Saved lists, together
Save dishes to lists and mark them **Tried it**. Invite friends as **Editors** (save and remove dishes) or **Viewers** (look and
mark Tried it), by name or with a link, and plan your next meal together.

### 6. Pick for me
Can't decide? ZotMunch spins your list and picks a dish at random.

<table align="center">
  <tr>
    <td align="center"><img src="docs/readme/saved.jpg" alt="Saved: a list shared with a friend, with All / Not yet / Tried it and Pick for me" width="240"><br><sub>Shared list</sub></td>
    <td align="center"><img src="docs/readme/pick.jpg" alt="Pick for me: the reel lands on one saved dish" width="240"><br><sub>Pick for me</sub></td>
  </tr>
</table>

## How it works

1. **Sign in** with Google or a code sent to your email.
2. **Set your preferences**: diet, allergens and favorite flavors.
3. **Discover** dishes by swiping or scrolling the Feed.
4. **Save** the ones you want into your lists.
5. **Decide together**: share a list, then let Pick for me choose.
6. **Post your own** finds for the next Anteater.

## Tech stack

| Layer | Tools |
| --- | --- |
| Front end | React 19, Vite, React Router, TanStack Query, plain CSS (mobile first) |
| Back end | Supabase: Postgres with row-level security, Auth, Storage, Edge Functions, pg_cron |
| APIs | Google Places API (New) and Maps JavaScript API; Google Cloud Vision and Natural Language for content checks |
| Hosting | Vercel (every push to `main` deploys to production) |

## Run locally

```bash
npm install
cp .env.example .env.local   # add the Supabase URL and publishable key
npm run dev                  # http://localhost:5173
npm run lint
npm run build
```

- `GOOGLE_MAPS_API_KEY` is optional. With it, Post searches restaurants on Google Maps; without it, Post searches restaurants
  already in the database.
- There is no local database: `npm run dev` talks to the live Supabase project, so anything you post or save there is real.

## Project structure

```
src/
  pages/        one file per screen (Discover, DishDetail, Saved, Post, Me, …)
  components/   shared pieces (FilterSheet, ShareDialog, PickDialog, ProductTour, …)
  lib/
    api.js      all data access (Supabase queries and RPCs)
    queries.js  React Query hooks and cache keys
    lists.js    Saved lists helpers
  styles/app.css
public/         mascots, avatars and demo dish photos
docs/readme/    images for this README
```

Database migrations, seed data and pgTAP tests live in a separate `supabase/` folder outside this repository.

---

<p align="center"><em>Built for Anteaters, by Anteaters.</em><br><sub>UCI IN4MATX 151 course project</sub></p>
