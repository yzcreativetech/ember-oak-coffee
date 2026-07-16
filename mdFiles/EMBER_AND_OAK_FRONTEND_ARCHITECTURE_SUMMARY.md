# Ember & Oak Coffee Co. --- Frontend Architecture Summary

## Tech Stack

-   HTML5
-   CSS3
-   Vanilla JavaScript
-   Git & GitHub
-   Netlify (Deployment)

> **Future-ready:** Structure prepared for Supabase integration without
> changing the UI architecture.

------------------------------------------------------------------------

# Project Structure

``` text
ember-and-oak/
│
├── index.html
├── menu.html
├── story.html
├── visit.html
├── journal.html
├── article.html
│
├── assets/
│   ├── images/
│   ├── icons/
│   ├── videos/
│   └── fonts/
│
├── css/
│   ├── global.css
│   ├── components.css
│   ├── utilities.css
│   ├── home.css
│   ├── menu.css
│   ├── story.css
│   ├── visit.css
│   ├── journal.css
│   └── article.css
│
├── js/
│   ├── components/
│   ├── data/
│   ├── pages/
│   ├── utils/
│   ├── config.js
│   ├── components.js
│   └── main.js
│
├── README.md
└── LICENSE
```

------------------------------------------------------------------------

# Website Pages

1.  Home
2.  Menu
3.  Our Story
4.  Visit Us
5.  Journal

Additional utility page:

-   Article Detail (`article.html`)

------------------------------------------------------------------------

# CSS Architecture

## global.css

-   Reset
-   Variables
-   Typography
-   Layout
-   Responsive foundation

## components.css

Reusable UI:

-   Navbar
-   Footer
-   Buttons
-   Cards
-   Forms
-   Badges
-   CTA
-   FAQ
-   Modal

## utilities.css

Reusable helper classes.

## Page CSS

Each page has its own stylesheet to keep styles modular.

------------------------------------------------------------------------

# JavaScript Architecture

## main.js

Global functionality

-   Mobile navigation
-   Sticky header
-   Active navigation
-   Scroll animations
-   Back-to-top
-   Global initialization

## components.js

Shared UI rendering

-   Header
-   Footer
-   Announcement Bar

## Page Scripts

-   home.js
-   menu.js
-   story.js
-   visit.js
-   journal.js
-   article.js

Each file contains only page-specific logic.

------------------------------------------------------------------------

# Local Data Layer

Until a backend is added, content lives in JavaScript data files.

Examples:

-   menu-data.js
-   article-data.js
-   review-data.js
-   event-data.js

Later these can be replaced with API calls without changing the UI.

------------------------------------------------------------------------

# Shared Components

Reusable components include:

-   Navbar
-   Footer
-   Buttons
-   Product Cards
-   Article Cards
-   Review Cards
-   Gallery Cards
-   Forms
-   CTA Sections
-   FAQ Accordion

------------------------------------------------------------------------

# Images Organization

``` text
assets/images/
├── shared/
├── home/
├── menu/
├── story/
├── visit/
└── journal/
```

------------------------------------------------------------------------

# Responsive Strategy

Mobile-first approach.

Breakpoints:

-   576px
-   768px
-   992px
-   1200px
-   1440px

------------------------------------------------------------------------

# Planned Frontend Features

## Global

-   Responsive navigation
-   Sticky header
-   Active navigation
-   Scroll reveal
-   Back-to-top
-   Lazy-loaded images

## Home

-   Hero carousel
-   Featured drinks
-   Reviews slider
-   Gallery

## Menu

-   Category filter
-   Search
-   Product badges

## Story

-   Timeline
-   Coffee origins
-   Gallery

## Visit

-   FAQ accordion
-   Contact form validation
-   Interactive map

## Journal

-   Article filtering
-   Featured article
-   Related articles

------------------------------------------------------------------------

# Backend Preparation

Current version:

``` text
Static Data
        │
        ▼
Page Scripts
        │
        ▼
Reusable Components
```

Future version:

``` text
Supabase
        │
        ▼
Service Layer
        │
        ▼
Page Scripts
        │
        ▼
Reusable Components
```

No UI rewrite will be required.

------------------------------------------------------------------------

# Development Roadmap

1.  Project Structure
2.  Global CSS
3.  Shared Components
4.  Home
5.  Menu
6.  Our Story
7.  Visit Us
8.  Journal
9.  JavaScript Features
10. Responsive Testing
11. Accessibility
12. Performance Optimization
13. Deployment
14. Portfolio Case Study

------------------------------------------------------------------------

# Future Scope

Reserved for later:

-   Supabase
-   Authentication
-   CMS
-   Online Ordering
-   Rewards
-   Admin Dashboard
-   Newsletter Backend
-   Contact Backend
-   Payment Integration
