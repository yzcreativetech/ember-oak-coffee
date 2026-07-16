# 02_UI_COMPONENT_LIBRARY

## Part 1 --- Foundations & Core Components

# Cover Page

**Project:** Ember & Oak Coffee Co.\
**Document:** UI Component Library\
**Version:** 1.0 (Planning Edition)

This document defines every reusable interface component used throughout
the Ember & Oak website. It complements the Brand Guidelines by
translating the brand into consistent, reusable UI patterns.

------------------------------------------------------------------------

# Document Purpose

The UI Component Library establishes a single source of truth for
interface design.

## Objectives

-   Promote consistency across all pages.
-   Reduce duplicated design work.
-   Simplify future development.
-   Improve usability and accessibility.
-   Prepare the frontend for future backend integration.

## Intended Audience

-   UI/UX Designers
-   Front-end Developers
-   Content Creators
-   Future Contributors

------------------------------------------------------------------------

# Design Principles

## Consistency

Every page should feel like part of the same product.

## Simplicity

Interfaces should remain clean, uncluttered, and easy to understand.

## Warmth

Earth tones, generous spacing, and natural imagery reinforce the café
atmosphere.

## Accessibility

Components should be usable with keyboard navigation, readable
typography, and sufficient color contrast.

## Reusability

Components are designed once and reused everywhere.

------------------------------------------------------------------------

# Layout System

## Philosophy

Layouts emphasize whitespace, readability, and visual hierarchy.

## Containers

-   Small
-   Medium
-   Large
-   Extra Large

## Vertical Rhythm

Use consistent spacing between sections and components.

## Page Structure

Announcement Bar → Navigation → Hero → Content Sections → CTA → Footer

------------------------------------------------------------------------

# Grid System

## Desktop

12-column responsive grid.

## Tablet

6--8 columns depending on content.

## Mobile

Single-column layout with stacked components.

## Gutters

Maintain consistent spacing between columns.

------------------------------------------------------------------------

# Responsive Rules

## Mobile First

Design begins with the smallest viewport before progressively enhancing
larger screens.

### Breakpoints

-   576px
-   768px
-   992px
-   1200px
-   1440px

### General Rules

-   Stack content naturally.
-   Maintain readable typography.
-   Keep touch targets comfortable.
-   Preserve image quality without cropping important content.

------------------------------------------------------------------------

# Navigation

## Purpose

Provide consistent access to all primary pages.

## Anatomy

-   Logo
-   Navigation Links
-   Primary CTA
-   Mobile Menu Button

## Variants

-   Desktop Navigation
-   Tablet Navigation
-   Mobile Drawer

## States

-   Default
-   Hover
-   Active
-   Sticky

## Accessibility

-   Keyboard accessible
-   Visible focus state
-   Current page indicated

## Implementation

-   HTML: all pages
-   CSS: components.css
-   JavaScript: components.js, main.js

------------------------------------------------------------------------

# Announcement Bar

## Purpose

Display important promotions or announcements.

## Content

-   Short promotional text
-   Optional CTA

## Variants

-   Promotion
-   Holiday Notice
-   Store Hours Update

Should remain subtle and dismissible in future versions.

------------------------------------------------------------------------

# Hero

## Purpose

Introduce the page and establish the emotional tone.

## Anatomy

-   Eyebrow
-   Headline
-   Supporting Text
-   Primary CTA
-   Secondary CTA
-   Hero Image

## Variants

-   Home Hero
-   Internal Page Hero

## Responsive

Desktop: Split layout

Tablet: Reduced spacing

Mobile: Single-column centered

## Accessibility

-   H1 heading
-   Keyboard-accessible CTAs
-   Decorative imagery excluded from screen readers

------------------------------------------------------------------------

# Buttons

## Purpose

Guide users toward important actions.

## Variants

-   Primary
-   Secondary
-   Outline
-   Icon

## States

-   Default
-   Hover
-   Active
-   Disabled

## Guidelines

-   Clear labels
-   Consistent sizing
-   Generous padding
-   High contrast

------------------------------------------------------------------------

# Section Headers

## Purpose

Introduce each major content section.

## Anatomy

-   Eyebrow
-   Heading
-   Supporting Text (optional)
-   CTA Link (optional)

Used consistently throughout all pages.

------------------------------------------------------------------------

# Drink Cards

## Purpose

Present beverages consistently across the Home and Menu pages.

## Anatomy

-   Product Image
-   Product Name
-   Description
-   Price
-   Badge

## Variants

-   Standard
-   Bestseller
-   Seasonal
-   New

## Responsive

4-column desktop, 2-column tablet, 1-column mobile.

------------------------------------------------------------------------

# Feature Cards

## Purpose

Highlight business strengths such as quality, sourcing, or hospitality.

## Anatomy

-   Icon
-   Title
-   Description

## Usage

Home page "Why Ember & Oak?" section and future marketing pages.

------------------------------------------------------------------------

# Coffee Origin Cards

## Purpose

Educate visitors about Philippine coffee regions.

## Anatomy

-   Region Image
-   Region Name
-   Origin Description
-   Flavor Notes

## Usage

Our Story page and Journal articles.

------------------------------------------------------------------------

# Review Cards

## Purpose

Build trust through customer testimonials.

## Anatomy

-   Rating
-   Customer Name
-   Review
-   Optional Avatar

## Variants

-   Standard
-   Featured

## Accessibility

Reviews remain readable without relying on star icons alone.

------------------------------------------------------------------------

## End of Part 1

The remaining components (Gallery, Forms, Footer, Icons, Motion,
Mapping, etc.) are documented in Parts 2 and 3.

## Part 2 --- Content, Interaction & Global Components

# Gallery Cards

## Purpose

Showcase the café atmosphere, signature drinks, and community moments
while encouraging visitors to explore the brand visually.

## Anatomy

-   Image
-   Optional title
-   Optional category
-   Hover overlay
-   Call-to-action

## Variants

-   Instagram-style square card
-   Masonry gallery card
-   Featured gallery card

## Responsive

-   Desktop: 3--4 columns
-   Tablet: 2 columns
-   Mobile: 1--2 columns

## Accessibility

-   Descriptive alt text
-   Keyboard accessible when clickable

------------------------------------------------------------------------

# Location Cards

## Purpose

Provide a quick overview of the café location and encourage in-person
visits.

## Anatomy

-   Location image
-   Address
-   Business hours summary
-   "Visit Us" CTA

## Variants

-   Homepage preview
-   Contact page detail

------------------------------------------------------------------------

# Article Cards

## Purpose

Preview Journal content and encourage article exploration.

## Anatomy

-   Featured image
-   Category
-   Title
-   Excerpt
-   Read time
-   CTA

## Variants

-   Featured article
-   Standard article
-   Compact article

------------------------------------------------------------------------

# Event Cards

## Purpose

Promote workshops, seasonal activities, and community events.

## Anatomy

-   Event image
-   Date
-   Title
-   Short description
-   CTA

## States

-   Upcoming
-   Registration Open
-   Sold Out (Future)
-   Completed

------------------------------------------------------------------------

# Forms

## Purpose

Collect visitor information clearly and accessibly.

## Components

-   Text input
-   Email input
-   Textarea
-   Select
-   Checkbox
-   Submit button

## Validation

-   Required fields
-   Inline error messages
-   Success confirmation

## Accessibility

-   Labels for every field
-   Keyboard support
-   Error messages linked to fields

------------------------------------------------------------------------

# FAQ Accordion

## Purpose

Answer common questions without overwhelming the page.

## Anatomy

-   Question
-   Expand icon
-   Answer

## States

-   Collapsed
-   Expanded

## Interaction

Only one answer should be expanded at a time by default.

------------------------------------------------------------------------

# Newsletter

## Purpose

Encourage visitors to stay connected.

## Anatomy

-   Heading
-   Supporting text
-   Email field
-   Subscribe button

## Success State

Display a friendly confirmation message after submission.

------------------------------------------------------------------------

# Footer

## Purpose

Provide consistent navigation and important business information.

## Anatomy

-   Logo
-   Navigation links
-   Contact details
-   Social media
-   Copyright

## Responsive

Desktop uses multiple columns; mobile stacks content vertically.

------------------------------------------------------------------------

# Icons

## Style

-   Outline icons
-   Rounded appearance
-   Consistent stroke weight
-   24px base size

## Categories

-   Coffee
-   Food
-   Location
-   Time
-   Social
-   Navigation
-   Amenities

## Accessibility

Decorative icons should be hidden from screen readers; meaningful icons
require labels.

------------------------------------------------------------------------

# Badges

## Purpose

Draw attention to important product information.

## Badge Types

-   Bestseller
-   New
-   Seasonal
-   Local Favorite
-   Limited Time

## Placement

-   Top corner of cards
-   Consistent spacing
-   Never obscure product imagery

## Color Usage

Use approved brand accent colors while maintaining sufficient contrast.

------------------------------------------------------------------------

## End of Part 2

The remaining foundation topics---including Shadows, Border Radius,
Spacing System, Motion & Animation, Empty States, Loading States,
Modals, Toast Notifications, Component Inventory, and implementation
mapping---will be covered in Part 3.

## Part 3 — System Behaviors, States, Inventory, and Technical Mapping

**Project:** Ember & Oak Coffee Co.  
**Website Type:** Five-page responsive portfolio website  
**Frontend Stack:** HTML, CSS, and Vanilla JavaScript  
**Brand Direction:** Warm, premium, modern Filipino neighborhood coffee shop  
**Tagline:** *Your Local Coffee Haven.*

---

# Shadows

Shadows should add depth without making the interface feel heavy. Ember & Oak uses soft, warm shadows that complement the brown, cream, and oak-inspired visual system.

## Shadow Principles

- Use subtle shadows for cards and small floating components.
- Use stronger shadows only for overlays, modals, sticky navigation, and elevated interactive elements.
- Avoid harsh pure-black shadows.
- Prefer warm brown-black values with low opacity.
- Shadows should support hierarchy rather than decorate every component.

## Shadow Tokens

```css
:root {
  --shadow-none: none;
  --shadow-xs: 0 1px 2px rgba(42, 28, 20, 0.06);
  --shadow-sm: 0 2px 8px rgba(42, 28, 20, 0.08);
  --shadow-md: 0 8px 24px rgba(42, 28, 20, 0.12);
  --shadow-lg: 0 16px 40px rgba(42, 28, 20, 0.16);
  --shadow-xl: 0 24px 64px rgba(42, 28, 20, 0.22);
  --shadow-focus: 0 0 0 3px rgba(180, 126, 78, 0.28);
}
```

## Recommended Usage

| Token | Usage |
|---|---|
| `--shadow-xs` | Inputs, badges, subtle dividers |
| `--shadow-sm` | Cards at rest |
| `--shadow-md` | Hovered cards, dropdown menus |
| `--shadow-lg` | Sticky navigation, modals |
| `--shadow-xl` | Full-screen overlays or promotional panels |
| `--shadow-focus` | Keyboard and accessible focus states |

```css
.drink-card { box-shadow: var(--shadow-sm); }
.drink-card:hover { box-shadow: var(--shadow-md); }
.site-header.is-scrolled { box-shadow: var(--shadow-sm); }
.modal__dialog { box-shadow: var(--shadow-xl); }
```

---

# Border Radius

Border radius should communicate warmth and approachability while preserving the premium brand identity.

## Radius Principles

- Small controls use restrained rounding.
- Cards use medium rounding.
- Images may use medium or large rounding.
- Pills and badges use fully rounded corners.
- Avoid excessive rounding on every section.
- Keep radius values consistent across all pages.

## Radius Tokens

```css
:root {
  --radius-none: 0;
  --radius-xs: 0.25rem;
  --radius-sm: 0.5rem;
  --radius-md: 0.75rem;
  --radius-lg: 1rem;
  --radius-xl: 1.5rem;
  --radius-2xl: 2rem;
  --radius-pill: 999px;
  --radius-circle: 50%;
}
```

| Component | Radius |
|---|---|
| Input fields | `--radius-sm` |
| Primary and secondary buttons | `--radius-sm` |
| Drink cards | `--radius-md` |
| Article and location cards | `--radius-lg` |
| Feature image panels | `--radius-xl` |
| Badges and filters | `--radius-pill` |
| Avatar or icon button | `--radius-circle` |
| Modal | `--radius-lg` |

---

# Spacing System

The spacing system follows a consistent scale to create rhythm, clarity, and predictable component behavior.

## Spacing Principles

- Use spacing tokens instead of arbitrary values.
- Maintain stronger spacing between sections than within components.
- Reduce spacing progressively on smaller screens.
- Preserve enough touch space for mobile controls.
- Use layout gaps instead of manual margins whenever possible.
- Avoid repeated one-off spacing values.

## Base Spacing Scale

```css
:root {
  --space-0: 0;
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-10: 2.5rem;
  --space-12: 3rem;
  --space-16: 4rem;
  --space-20: 5rem;
  --space-24: 6rem;
  --space-32: 8rem;
}
```

## Semantic Spacing Tokens

```css
:root {
  --page-gutter-mobile: var(--space-4);
  --page-gutter-tablet: var(--space-8);
  --page-gutter-desktop: var(--space-12);
  --section-space-mobile: var(--space-16);
  --section-space-tablet: var(--space-20);
  --section-space-desktop: var(--space-24);
  --card-padding-sm: var(--space-4);
  --card-padding-md: var(--space-6);
  --card-padding-lg: var(--space-8);
  --component-gap-sm: var(--space-2);
  --component-gap-md: var(--space-4);
  --component-gap-lg: var(--space-6);
}
```

```css
.section { padding-block: var(--section-space-mobile); }

.container {
  width: min(100% - (var(--page-gutter-mobile) * 2), 1200px);
  margin-inline: auto;
}

@media (min-width: 48rem) {
  .section { padding-block: var(--section-space-tablet); }
  .container {
    width: min(100% - (var(--page-gutter-tablet) * 2), 1200px);
  }
}

@media (min-width: 75rem) {
  .section { padding-block: var(--section-space-desktop); }
  .container {
    width: min(100% - (var(--page-gutter-desktop) * 2), 1200px);
  }
}
```

---

# Motion & Animation

Motion should feel calm, intentional, and polished. Animation must support comprehension and feedback rather than distract from content.

## Motion Principles

- Keep animations short and subtle.
- Use motion to communicate state changes.
- Preserve natural movement direction.
- Avoid large parallax effects and aggressive transitions.
- Respect reduced-motion preferences.
- Do not delay access to important information.
- Avoid repeatedly animating large blocks of text.

## Duration and Easing Tokens

```css
:root {
  --duration-instant: 100ms;
  --duration-fast: 160ms;
  --duration-normal: 240ms;
  --duration-slow: 360ms;
  --duration-reveal: 600ms;
  --ease-standard: cubic-bezier(0.2, 0, 0, 1);
  --ease-enter: cubic-bezier(0, 0, 0.2, 1);
  --ease-exit: cubic-bezier(0.4, 0, 1, 1);
  --ease-emphasis: cubic-bezier(0.2, 0.8, 0.2, 1);
}
```

```css
.button,
.card,
.nav-link,
.icon-button,
.form-control {
  transition:
    color var(--duration-fast) var(--ease-standard),
    background-color var(--duration-fast) var(--ease-standard),
    border-color var(--duration-fast) var(--ease-standard),
    box-shadow var(--duration-normal) var(--ease-standard),
    transform var(--duration-normal) var(--ease-standard);
}

.button:hover { transform: translateY(-2px); }
.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-md);
}
.card__media img {
  transition: transform var(--duration-slow) var(--ease-standard);
}
.card:hover .card__media img { transform: scale(1.035); }
```

## Scroll Reveal

```css
.reveal {
  opacity: 0;
  transform: translateY(1.5rem);
  transition:
    opacity var(--duration-reveal) var(--ease-enter),
    transform var(--duration-reveal) var(--ease-enter);
}

.reveal.is-visible {
  opacity: 1;
  transform: translateY(0);
}
```

## Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

JavaScript may control mobile navigation, scroll reveal state, scrolled-header state, accordions, modals, toasts, filters, galleries, and loading states. CSS remains responsible for the visual animation.

---

# Empty States

Empty states explain why content is missing and guide the visitor toward a useful next action.

## Empty-State Structure

1. Small visual or icon
2. Clear title
3. Helpful supporting message
4. Primary action when relevant
5. Optional secondary action

## Common Empty States

### No Menu Results

**Title:** No menu items found  
**Message:** Try another category or clear your search to view all available items.  
**Primary Action:** Clear Filters

### No Journal Results

**Title:** No stories match your search  
**Message:** Try a broader keyword or browse all journal categories.  
**Primary Action:** View All Stories

### No Seasonal Specials

**Title:** Something new is brewing  
**Message:** Our next seasonal collection will be announced soon.  
**Primary Action:** Join the Newsletter

### Empty Gallery

**Title:** More café moments coming soon  
**Message:** New photos from Ember & Oak will be added here shortly.

### No Upcoming Events

**Title:** No upcoming events yet  
**Message:** Coffee workshops and community gatherings will appear here when scheduled.  
**Primary Action:** Follow Us

```html
<div class="empty-state" role="status">
  <div class="empty-state__icon" aria-hidden="true">
    <svg><!-- icon --></svg>
  </div>
  <h3 class="empty-state__title">No menu items found</h3>
  <p class="empty-state__message">
    Try another category or clear your search to view all available items.
  </p>
  <button class="button button--primary" type="button">
    Clear Filters
  </button>
</div>
```

---

# Loading States

Loading states reassure visitors that content or actions are being processed.

## Loading-State Types

- Button loading state
- Card skeleton
- Gallery skeleton
- Page-section loading state
- Inline form submission state
- Modal loading state

```html
<button
  class="button button--primary is-loading"
  type="submit"
  disabled
  aria-busy="true"
>
  <span class="button__spinner" aria-hidden="true"></span>
  <span>Sending...</span>
</button>
```

```html
<article class="card-skeleton" aria-hidden="true">
  <div class="skeleton skeleton--media"></div>
  <div class="card-skeleton__body">
    <div class="skeleton skeleton--title"></div>
    <div class="skeleton skeleton--text"></div>
    <div class="skeleton skeleton--text skeleton--short"></div>
  </div>
</article>
```

```css
.skeleton {
  position: relative;
  overflow: hidden;
  background: rgba(91, 62, 45, 0.09);
  border-radius: var(--radius-sm);
}

.skeleton::after {
  content: "";
  position: absolute;
  inset: 0;
  transform: translateX(-100%);
  background: linear-gradient(
    90deg,
    transparent,
    rgba(255, 255, 255, 0.55),
    transparent
  );
  animation: skeleton-shimmer 1.4s infinite;
}

@keyframes skeleton-shimmer {
  to { transform: translateX(100%); }
}
```

## Accessibility Rules

- Use `aria-busy="true"` on a region being updated.
- Disable action buttons during submission.
- Do not announce decorative skeleton elements.
- Use visible text such as “Loading menu…” where context matters.
- Restore keyboard focus after loading when necessary.

---

# Modals

Modals are reserved for focused tasks that should temporarily interrupt the current page.

## Approved Modal Uses

- Menu item details
- Order-ahead notice
- Gallery lightbox
- Newsletter confirmation
- Contact success confirmation
- Future login or loyalty prompts
- Allergy notice if required later

## Modal Anatomy

- Overlay
- Dialog container
- Close button
- Optional eyebrow label
- Title
- Supporting content
- Action area
- Optional media

```html
<div class="modal" id="menu-item-modal" hidden>
  <div class="modal__backdrop" data-modal-close></div>

  <section
    class="modal__dialog"
    role="dialog"
    aria-modal="true"
    aria-labelledby="menu-item-modal-title"
    tabindex="-1"
  >
    <button
      class="icon-button modal__close"
      type="button"
      aria-label="Close dialog"
      data-modal-close
    >
      <svg aria-hidden="true"><!-- close icon --></svg>
    </button>

    <div class="modal__content">
      <p class="eyebrow">Signature Drink</p>
      <h2 id="menu-item-modal-title">Ember Latte</h2>
      <p>
        Espresso, caramel, and a hint of toffee, finished with silky milk.
      </p>
    </div>
  </section>
</div>
```

## Modal Behavior

When opened:

- Remove the `hidden` attribute.
- Store the previously focused element.
- Move focus to the dialog.
- Lock background scrolling.
- Trap keyboard focus inside the dialog.
- Close on the Escape key.
- Close when the backdrop or close button is selected.

When closed:

- Restore the `hidden` attribute.
- Unlock scrolling.
- Return focus to the trigger element.

---

# Toast Notifications

Toast notifications provide lightweight feedback without interrupting the visitor’s workflow.

## Approved Toast Types

- Success
- Information
- Warning
- Error

## Example Messages

**Success**

- Your message has been sent.
- You’re now subscribed to Ember & Oak updates.
- Menu filters have been cleared.

**Information**

- Seasonal items are available for a limited time.
- Online ordering is coming soon.

**Warning**

- Please review the highlighted fields.
- Some menu items may be unavailable today.

**Error**

- We couldn’t send your message. Please try again.
- Something went wrong while loading the menu.

```html
<div
  class="toast toast--success"
  role="status"
  aria-live="polite"
  aria-atomic="true"
>
  <div class="toast__icon" aria-hidden="true">
    <svg><!-- success icon --></svg>
  </div>
  <div class="toast__content">
    <p class="toast__title">Message sent</p>
    <p class="toast__message">
      Thanks for reaching out. We’ll get back to you soon.
    </p>
  </div>
  <button
    class="icon-button toast__close"
    type="button"
    aria-label="Dismiss notification"
  >
    <svg aria-hidden="true"><!-- close icon --></svg>
  </button>
</div>
```

## Toast Behavior

- Display near the lower-right corner on desktop.
- Display full-width above the safe area on mobile.
- Auto-dismiss informational and success messages after about five seconds.
- Keep error messages visible longer or until dismissed.
- Pause dismissal when hovered or keyboard-focused.
- Never use a toast as the only location for critical instructions.

---

# Component Inventory

## Global Components

| Component | Home | Menu | Our Story | Visit Us | Journal |
|---|---:|---:|---:|---:|---:|
| Announcement Bar | ✓ | ✓ | ✓ | ✓ | ✓ |
| Site Header | ✓ | ✓ | ✓ | ✓ | ✓ |
| Desktop Navigation | ✓ | ✓ | ✓ | ✓ | ✓ |
| Mobile Navigation | ✓ | ✓ | ✓ | ✓ | ✓ |
| Page Hero | ✓ | ✓ | ✓ | ✓ | ✓ |
| Breadcrumbs | Optional | Optional | Optional | Optional | Optional |
| Buttons | ✓ | ✓ | ✓ | ✓ | ✓ |
| Section Header | ✓ | ✓ | ✓ | ✓ | ✓ |
| Footer | ✓ | ✓ | ✓ | ✓ | ✓ |
| Newsletter Form | ✓ | Optional | Optional | Optional | ✓ |
| Toast Container | ✓ | ✓ | ✓ | ✓ | ✓ |
| Modal System | Optional | ✓ | Optional | Optional | ✓ |

## Content Components

| Component | Primary Page |
|---|---|
| Signature Drink Card | Home / Menu |
| Menu Item Card | Menu |
| Coffee Origin Card | Home / Our Story |
| Feature Card | Home / Our Story |
| Review Card | Home |
| Gallery Card | Home / Our Story / Visit Us |
| Location Card | Visit Us |
| Article Card | Journal |
| Event Card | Journal / Future Events |
| FAQ Accordion | Visit Us |
| Team Card | Our Story |
| Value Card | Our Story |
| Seasonal Special Card | Home / Menu |
| Contact Information Block | Visit Us |
| Opening Hours Table | Visit Us |
| Social Media Card | Home / Footer |

## Form Components

| Component | Usage |
|---|---|
| Text Input | Contact, newsletter, journal search |
| Email Input | Contact and newsletter |
| Telephone Input | Contact |
| Text Area | Contact |
| Select Field | Inquiry type or future menu options |
| Search Field | Menu and Journal |
| Checkbox | Consent and preferences |
| Form Validation Message | All forms |
| Submit Button | All forms |

## Feedback Components

| Component | Usage |
|---|---|
| Empty State | Menu, Journal, Events |
| Skeleton Loader | Menu, Journal, Gallery |
| Inline Spinner | Buttons and filters |
| Modal | Menu details and gallery |
| Toast | Submission and system feedback |
| Error Banner | Major page-loading errors |
| Success Panel | Form confirmation |

---

# CSS / JavaScript / HTML Mapping

## Recommended File Structure

```text
ember-and-oak/
│
├── index.html
├── menu.html
├── our-story.html
├── visit-us.html
├── journal.html
├── article.html
│
├── assets/
│   ├── images/
│   │   ├── shared/
│   │   │   ├── logos/
│   │   │   ├── backgrounds/
│   │   │   ├── textures/
│   │   │   └── placeholders/
│   │   │
│   │   ├── home/
│   │   ├── menu/
│   │   ├── our-story/
│   │   ├── visit-us/
│   │   ├── journal/
│   │   └── article/
│   │
│   ├── icons/
│   └── fonts/
│
├── css/
│   ├── reset.css
│   ├── tokens.css
│   ├── base.css
│   ├── layout.css
│   ├── utilities.css
│   ├── animations.css
│   │
│   ├── components/
│   │   ├── announcement-bar.css
│   │   ├── navigation.css
│   │   ├── hero.css
│   │   ├── buttons.css
│   │   ├── section-header.css
│   │   │
│   │   ├── drink-card.css
│   │   ├── feature-card.css
│   │   ├── origin-card.css
│   │   ├── review-card.css
│   │   ├── gallery-card.css
│   │   ├── location-card.css
│   │   ├── article-card.css
│   │   ├── event-card.css
│   │   │
│   │   ├── badges.css
│   │   ├── forms.css
│   │   ├── accordion.css
│   │   ├── newsletter.css
│   │   ├── modal.css
│   │   ├── toast.css
│   │   ├── loading.css
│   │   ├── empty-states.css
│   │   └── footer.css
│   │
│   └── pages/
│       ├── home.css
│       ├── menu.css
│       ├── our-story.css
│       ├── visit-us.css
│       ├── journal.css
│       └── article.css
│
├── js/
│   ├── core/
│   │   ├── app.js
│   │   ├── components.js
│   │   ├── helpers.js
│   │   └── config.js
│   │
│   ├── components/
│   │   ├── navigation.js
│   │   ├── carousel.js
│   │   ├── menu-filter.js
│   │   ├── search.js
│   │   ├── accordion.js
│   │   ├── gallery.js
│   │   ├── modal.js
│   │   ├── toast.js
│   │   ├── forms.js
│   │   ├── reveal.js
│   │   ├── newsletter.js
│   │   └── opening-hours.js
│   │
│   ├── renderers/
│   │   ├── drink-card.js
│   │   ├── origin-card.js
│   │   ├── review-card.js
│   │   ├── gallery-card.js
│   │   ├── article-card.js
│   │   └── event-card.js
│   │
│   ├── data/
│   │   ├── menu-data.js
│   │   ├── reviews-data.js
│   │   ├── origins-data.js
│   │   ├── gallery-data.js
│   │   ├── articles-data.js
│   │   ├── events-data.js
│   │   ├── team-data.js
│   │   └── store-data.js
│   │
│   ├── services/
│   │   ├── menu-service.js
│   │   ├── article-service.js
│   │   ├── event-service.js
│   │   └── store-service.js
│   │
│   └── pages/
│       ├── home.js
│       ├── menu.js
│       ├── our-story.js
│       ├── visit-us.js
│       ├── journal.js
│       └── article.js
│
├── favicon.svg
├── manifest.json
├── robots.txt
├── sitemap.xml
├── README.md
└── LICENSE
```

## Component Mapping Table

| Component | HTML Location | CSS File | JavaScript File |
|---|---|---|---|
| Announcement Bar | Shared page markup | `announcement-bar.css` | Optional |
| Navigation | Shared page markup | `navigation.css` | `navigation.js` |
| Hero | Each page | `hero.css` + page CSS | Optional |
| Buttons | All pages | `buttons.css` | None |
| Section Headers | All pages | `base.css` or `layout.css` | None |
| Drink Cards | Home / Menu | `cards.css` | `home.js`, `menu.js` |
| Feature Cards | Home / Our Story | `cards.css` | Optional |
| Origin Cards | Home / Our Story | `cards.css` | `home.js` or `our-story.js` |
| Review Cards | Home | `cards.css` | `home.js` |
| Gallery Cards | Multiple pages | `cards.css` | `modal.js` |
| Location Cards | Visit Us | `cards.css` | `visit-us.js` |
| Article Cards | Journal | `cards.css` | `journal.js` |
| Event Cards | Journal / Future | `cards.css` | `journal.js` |
| Forms | Visit Us / Footer | `forms.css` | `forms.js` |
| FAQ Accordion | Visit Us | `accordion.css` | `accordion.js` |
| Newsletter | Home / Footer | `newsletter.css` | `newsletter.js` |
| Footer | Shared page markup | `footer.css` | Optional |
| Empty States | Dynamic content regions | `loading.css` | Page script |
| Skeleton Loaders | Dynamic content regions | `loading.css` | Page script |
| Modals | Shared page markup | `modal.css` | `modal.js` |
| Toasts | Shared container | `toast.css` | `toast.js` |

## Responsibility Boundaries

### HTML

- Semantic page structure
- Headings and content hierarchy
- Navigation links
- Accessible labels
- Form controls
- Component containers
- Fallback content
- Progressive-enhancement content

### CSS

- Brand tokens
- Typography
- Layout and grid
- Responsive behavior
- Component styling
- Hover and focus states
- Animation appearance
- Loading visuals
- Print behavior

### JavaScript

- Navigation interactions
- Filtering and searching
- Data rendering
- Accordions
- Modal behavior
- Toast notifications
- Form validation and submission states
- Gallery lightbox
- Scroll reveals
- Future API communication

---

# Future Backend Mapping

The initial portfolio version will use local JavaScript data and static forms. The architecture should make future migration to a backend possible without redesigning the UI.

## Backend-Ready Principle

UI components should consume structured data rather than embedding every item directly into page-specific JavaScript.

```js
{
  id: "ember-latte",
  name: "Ember Latte",
  category: "signature",
  description: "Espresso, caramel, and a hint of toffee with silky milk.",
  price: 165,
  image: "assets/images/menu/ember-latte.webp",
  badges: ["bestseller"],
  available: true,
  featured: true
}
```

## Local-to-Backend Migration

| Current Source | Future Backend Source |
|---|---|
| `menu-data.js` | `menu_items` database table |
| `origins-data.js` | `coffee_origins` table |
| `reviews-data.js` | `customer_reviews` table |
| `articles-data.js` | `journal_articles` table or CMS |
| `events-data.js` | `events` table |
| Static business hours | `store_locations` or `business_hours` table |
| Static seasonal items | `seasonal_campaigns` table |
| Contact form mock submission | `contact_inquiries` table or email service |
| Newsletter mock submission | `newsletter_subscribers` table or email platform |

## Potential Backend Tables

### `menu_categories`

```text
id
name
slug
description
display_order
is_active
created_at
updated_at
```

### `menu_items`

```text
id
category_id
name
slug
description
price
image_url
is_featured
is_bestseller
is_seasonal
is_available
display_order
created_at
updated_at
```

### `coffee_origins`

```text
id
region
province
bean_variety
flavor_notes
roast_level
brewing_method
description
image_url
is_featured
```

### `journal_articles`

```text
id
title
slug
excerpt
content
cover_image_url
category
author
published_at
status
```

### `customer_reviews`

```text
id
customer_name
rating
review_text
is_approved
is_featured
created_at
```

### `events`

```text
id
title
description
event_date
start_time
end_time
location
image_url
registration_url
status
```

### `contact_inquiries`

```text
id
full_name
email
phone
inquiry_type
message
status
created_at
```

### `newsletter_subscribers`

```text
id
email
status
source
subscribed_at
unsubscribed_at
```

### `store_locations`

```text
id
name
address
city
province
postal_code
phone
email
latitude
longitude
map_url
is_active
```

### `business_hours`

```text
id
location_id
day_of_week
opening_time
closing_time
is_closed
special_note
```

## Future Service Options

- Supabase for database, authentication, and storage
- Netlify Forms or Formspree for contact submissions
- Resend or EmailJS for email notifications
- Mailchimp, Brevo, or ConvertKit for newsletters
- Cloudinary or Supabase Storage for images
- Headless CMS for journal content
- Google Maps for location display
- Online ordering provider or custom ordering system
- Loyalty and rewards platform
- Analytics and conversion tracking

## Future Authentication Mapping

Authentication is not required for the initial portfolio release. It may later support:

- Customer accounts
- Order history
- Saved favorite drinks
- Loyalty points
- Event registration
- Newsletter preferences
- Staff content management

## Future Admin Features

A future admin dashboard could allow authorized staff to:

- Add and edit menu items
- Mark items unavailable
- Publish seasonal specials
- Manage articles and events
- Approve reviews
- View contact inquiries
- Update business hours
- Upload gallery images
- Manage newsletter subscribers

## Progressive Enhancement Rule

The core website must remain usable when JavaScript or backend services are unavailable.

- Navigation links remain standard links.
- Menu content has a readable fallback.
- Contact details remain visible.
- Form controls retain clear labels.
- Important business information is never hidden behind JavaScript alone.
- Loading failures produce useful error and retry states.

---

# Part 3 Completion Checklist

- [x] Shadow tokens and usage
- [x] Border-radius scale
- [x] Spacing system
- [x] Motion and animation rules
- [x] Reduced-motion support
- [x] Empty-state patterns
- [x] Loading-state patterns
- [x] Accessible modal structure
- [x] Toast-notification system
- [x] Component inventory
- [x] HTML, CSS, and JavaScript mapping
- [x] Suggested frontend file structure
- [x] Local-data-to-backend mapping
- [x] Potential future database tables
- [x] Progressive-enhancement guidance

---

**End of Part 3**