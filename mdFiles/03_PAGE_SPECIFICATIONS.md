# 03_PAGE_SPECIFICATIONS_PART_1A.md

# Ember & Oak Coffee Co.
## Page Specifications
### Part 1A — Foundation & Documentation Standards

---

**Project Name**

Ember & Oak Coffee Co.

**Website Type**

Modern Filipino Neighborhood Coffee Shop

**Location**

San Jose del Monte, Bulacan

**Frontend Stack**

HTML5
CSS3
Vanilla JavaScript

**Future Backend**

Supabase

**Version**

1.0

**Status**

Planning Phase

---

# Document Purpose

This document serves as the master specification for every page of the
Ember & Oak Coffee Co. website.

Unlike a traditional sitemap or wireframe, this document describes the
complete behavior and intent of every section before development begins.

Its purpose is to ensure that:

- Every page has a clear business objective.
- Every section exists for a specific reason.
- Every component follows a consistent design language.
- Every interaction is documented before coding.
- Every future enhancement has an architectural place.

This document becomes the primary reference for:

- UI Design
- UX Design
- HTML Development
- CSS Development
- JavaScript Development
- Future Backend Integration

When implementation begins, developers should rarely need to make design
decisions because they have already been documented here.

---

# Design Philosophy

The Ember & Oak website is designed around one central idea:

> **Create the feeling of walking into a warm neighborhood coffee shop before the visitor ever steps inside.**

The website should never feel like an online menu.

Instead, it should feel like an experience.

Every section should invite visitors to:

- Explore
- Stay longer
- Discover Philippine coffee
- Trust the brand
- Visit the café

---

## Brand Personality

The visual language should communicate:

- Warm
- Premium
- Modern
- Relaxing
- Authentic
- Friendly
- Community-focused

Never feel:

- Corporate
- Cold
- Overly luxurious
- Busy
- Cluttered

---

## Design Principles

### 1. Simplicity

Interfaces should be easy to understand within seconds.

Avoid unnecessary decoration.

Every visual element must have a purpose.

---

### 2. Warmth

The interface should feel welcoming.

Use:

- warm colors
- rounded corners
- comfortable spacing
- natural photography

Avoid:

- sharp interfaces
- sterile white layouts
- excessive gradients

---

### 3. Storytelling

Visitors should slowly discover:

- the coffee
- the people
- the philosophy
- the location

instead of seeing everything immediately.

---

### 4. Visual Hierarchy

Every page should naturally guide attention.

Order:

1. Heading
2. Supporting Text
3. CTA
4. Imagery
5. Supporting Details

---

### 5. Consistency

Every page should feel like it belongs to the same website.

Typography

Spacing

Buttons

Cards

Animations

Colors

must remain consistent.

---

### 6. Accessibility

Accessibility is never optional.

All visitors should comfortably use the website regardless of ability.

The design should meet WCAG AA standards whenever possible.

---

### 7. Performance

Fast websites create better experiences.

Every component should consider:

- optimized images
- minimal JavaScript
- reusable CSS
- lazy loading
- responsive assets

---

# User Experience Goals

After visiting the homepage, the visitor should immediately know:

✔ What Ember & Oak is

✔ What makes it different

✔ Where it is located

✔ Why Philippine coffee matters

✔ What to do next

---

# Website Goals

Primary Goals

- Increase café visits
- Build brand awareness
- Showcase local coffee
- Encourage newsletter signups
- Promote seasonal drinks

Secondary Goals

- Improve SEO
- Encourage social sharing
- Build community trust
- Prepare for future online ordering

---

# Page Specification Standards

Every page follows the exact same documentation structure.

Each section must contain:

---

## Purpose

Why does this section exist?

What business objective does it solve?

---

## User Goal

What should the visitor accomplish?

---

## Content

Actual copy displayed.

Examples:

Heading

Paragraph

Buttons

Badges

Icons

---

## Components Used

Every reusable component.

Examples

Navbar

Buttons

Cards

Gallery

Footer

Accordion

---

## Layout

Describe visual arrangement.

Desktop

Tablet

Mobile

---

## Visual Assets

Images

Illustrations

Icons

Backgrounds

Decorative graphics

---

## Interaction

Hover

Click

Scroll

Keyboard

Touch

---

## Animation

Reveal

Fade

Scale

Slide

Loading

Hover

---

## Accessibility

Heading hierarchy

ARIA labels

Keyboard navigation

Focus order

Contrast

Screen readers

---

## Performance

Lazy loading

Image optimization

Responsive images

Reduced animations

---

## SEO

Heading structure

Metadata

Schema opportunities

Alt text

Internal linking

---

## JavaScript

Which interactions require JavaScript?

Examples

Filtering

Accordion

Scroll Reveal

Gallery

Navigation

Modal

---

## Future Backend

Which database table will eventually control this content?

Examples

menu_items

journal_articles

customer_reviews

coffee_origins

---

# Naming Conventions

Consistency is critical throughout development.

---

## HTML

Use semantic HTML whenever possible.

Examples

```html
<header>

<nav>

<main>

<section>

<article>

<footer>
```

Never use div when a semantic element exists.

---

## CSS

Use kebab-case.

Good

```css
.hero-section

.drink-card

.section-heading

.newsletter-form
```

Avoid

```css
HeroSection

drinkCard

SectionHeading
```

---

## CSS Variables

Always use tokens.

Example

```css
--color-primary

--color-secondary

--space-6

--shadow-md

--radius-lg
```

---

## JavaScript

Use camelCase.

Examples

```javascript
menuFilter()

openModal()

toggleNavigation()

renderArticles()

loadReviews()
```

Variables

```javascript
featuredDrinks

currentCategory

selectedOrigin
```

---

## Files

HTML

```
index.html

menu.html

our-story.html

visit-us.html

journal.html

article.html
```

CSS

```
home.css

menu.css

our-story.css

visit-us.css

journal.css
```

JavaScript

```
home.js

menu.js

our-story.js

visit-us.js

journal.js
```

---

## Images

Lowercase

Hyphenated

Examples

```
hero-coffee.webp

ember-latte.webp

coffee-origin-benguet.webp

customer-review-01.webp
```

---

## Icons

```
icon-menu.svg

icon-instagram.svg

icon-location.svg

icon-phone.svg
```

---

# Component References

Every page is built from reusable components.

These components should never be redesigned individually.

Instead, update the component once and every page benefits.

---

# Global Components

These appear across almost every page.

## Announcement Bar

Purpose

Display announcements.

Examples

New drinks

Holiday hours

Promotions

---

## Navigation

Desktop

Tablet

Mobile

Sticky on scroll

---

## Hero

Large visual introduction.

Contains:

Heading

Subheading

CTA

Background

Hero Image

---

## Buttons

Primary

Secondary

Outline

Text Link

Icon Button

---

## Section Header

Every content section begins with:

Eyebrow

Heading

Supporting paragraph

---

## Cards

Used for

Drinks

Articles

Reviews

Features

Origins

Events

Gallery

---

## Forms

Contact

Newsletter

Future Reservations

---

## FAQ Accordion

Expandable content

Accessible

Keyboard friendly

---

## Gallery

Responsive image grid.

Future lightbox.

---

## Footer

Contains

Navigation

Contact Information

Business Hours

Social Links

Newsletter

Copyright

---

# Shared Design Tokens

All pages inherit:

Typography

Spacing

Colors

Shadows

Radius

Animations

Buttons

Grid

Containers

These should never be overridden unless absolutely necessary.

---

# Component Lifecycle

Every component follows this lifecycle.

Design

↓

Document

↓

HTML

↓

CSS

↓

JavaScript

↓

Responsive Testing

↓

Accessibility Testing

↓

Performance Optimization

↓

Future Backend Integration

---

# Future Backend References

Although this portfolio version uses local JavaScript data, every
component is designed for future migration.

Examples

Hero

↓

CMS

Menu

↓

menu_items

Reviews

↓

customer_reviews

Articles

↓

journal_articles

Newsletter

↓

newsletter_subscribers

Coffee Origins

↓

coffee_origins

Store Information

↓

store_locations

Business Hours

↓

business_hours

---

# Developer Notes

This document intentionally focuses on architecture before implementation.

The goal is to eliminate uncertainty during development.

Every design decision should be documented before a single line of HTML,
CSS, or JavaScript is written.

Future documents (Part 1B onward) will specify every page section using
the standards established here.

---

**End of Part 1A**

# 03_PAGE_SPECIFICATIONS_PART_1B.md

# Ember & Oak Coffee Co.
## Home Page Specifications
### Part 1B

---

# Home Page Overview

## Page Purpose

The Home Page serves as the digital storefront of Ember & Oak Coffee Co.

Its primary objective is to introduce visitors to the brand, communicate the café's personality, showcase signature offerings, and encourage visitors to either explore the menu or visit the physical location.

Unlike a traditional online menu, the homepage is designed to create an emotional connection by combining storytelling, premium visuals, and authentic Filipino coffee culture.

---

## Business Objectives

- Build immediate brand recognition.
- Showcase Ember & Oak's identity.
- Promote signature drinks.
- Highlight Philippine coffee.
- Increase in-store visits.
- Encourage menu exploration.
- Build trust through reviews.
- Promote seasonal offerings.

---

## Primary User Goals

Visitors should quickly understand:

- What Ember & Oak is.
- Where it is located.
- What makes it unique.
- What coffee they serve.
- Why they should visit.
- What action to take next.

---

# Section 01
# Hero Banner

---

## Purpose

The Hero Banner creates the first impression of the brand.

Within the first few seconds, visitors should immediately recognize Ember & Oak as a warm, modern Filipino neighborhood coffee shop.

---

## Business Goal

Encourage users to:

- Explore the Menu
- Visit the Café
- Learn the Brand Story

---

## User Goal

Visitors should instantly answer:

- Where am I?
- What kind of coffee shop is this?
- Is this a place I'd like to visit?

---

## Content

### Eyebrow

Modern Filipino Neighborhood Coffee Shop

### Main Heading (H1)

Your Local Coffee Haven.

### Supporting Text

Discover handcrafted coffee made with locally sourced Philippine beans, freshly baked pastries, and a welcoming atmosphere designed for meaningful conversations.

### Primary CTA

Explore Menu

### Secondary CTA

Visit Us

---

## Visual Assets

Background

- Warm café interior
- Wooden textures
- Natural lighting

Foreground

- Signature coffee mug
- Latte art
- Steam effect

Overlay

Dark brown transparent overlay for readability.

---

## Components Used

- Announcement Bar
- Navigation
- Hero Component
- Primary Button
- Secondary Button
- Scroll Indicator

---

## Desktop Layout

```
---------------------------------------------------

LOGO             NAVIGATION

Headline

Description

CTA Buttons

Coffee Mug

---------------------------------------------------
```

---

## Tablet Layout

Maintain two-column layout.

Reduce image size.

Increase text width.

---

## Mobile Layout

Stack vertically.

Headline

Description

Buttons

Hero Image

Scroll Indicator

---

## Animations

- Fade-in headline
- Fade-in description
- Button hover
- Scroll indicator bounce
- Background image zoom

---

## Accessibility

- One H1 only
- Decorative images hidden
- Keyboard focus visible
- Contrast ratio AA+

---

## SEO

Keywords

Coffee Shop

San Jose del Monte

Philippine Coffee

Specialty Coffee

Bulacan Coffee Shop

---

## JavaScript

- Scroll Indicator Fade
- Sticky Navigation
- Future analytics

---

## Future Backend

CMS Hero Section

Fields

- heading
- subheading
- image
- CTA buttons

---

# Section 02
# Featured Signature Drinks

---

## Purpose

Highlight Ember & Oak's most recognizable drinks.

These are the drinks that define the brand.

---

## Business Goal

Increase interest in premium beverages.

---

## User Goal

Quickly discover the café's specialties.

---

## Content

Heading

Featured Signature Drinks

Description

Our handcrafted favorites, made with carefully selected ingredients and brewed to perfection.

Cards

- Ember Latte
- Oak Mocha
- Spanish Latte
- Honey Cinnamon Latte

---

## Components

- Section Header
- Drink Cards
- CTA Button

---

## Card Information

Each card displays:

Drink Image

Drink Name

Short Description

Price

Badge

- Bestseller
- New

---

## Desktop Layout

4-column grid

---

## Tablet Layout

2 × 2 Grid

---

## Mobile Layout

Horizontal swipe carousel

---

## Animations

Card hover

Image zoom

Lift effect

---

## Accessibility

Images require alt text.

Buttons require labels.

Cards remain keyboard accessible.

---

## JavaScript

Future

Drink filtering

Favorite button

Quick View Modal

---

## Future Backend

menu_items

featured=true

---

# Section 03
# Discover Philippine Coffee

---

## Purpose

Educate visitors about locally sourced coffee.

This is the unique selling proposition of Ember & Oak.

---

## Business Goal

Promote Filipino coffee culture.

Support local coffee farmers.

Differentiate from competitors.

---

## User Goal

Learn where Ember & Oak coffee comes from.

---

## Content

Heading

Discover Philippine Coffee

Description

Every cup begins with beans sourced from some of the country's finest coffee-growing regions.

Cards

- Benguet Arabica
- Sagada Arabica
- Kapeng Barako
- Bukidnon
- Mt. Apo

Each card displays

Photo

Province

Flavor Notes

Roast

---

## Components

Section Header

Origin Cards

Primary CTA

---

## Desktop Layout

5-column responsive grid

---

## Tablet

2-column grid

---

## Mobile

Horizontal scroll cards

---

## Animations

Fade

Card Hover

Image Zoom

---

## Accessibility

Readable card text.

Decorative graphics hidden.

---

## JavaScript

Future

Interactive Philippine Map

Coffee Origin Modal

---

## Future Backend

coffee_origins

---

# Section 04
# Why Ember & Oak?

---

## Purpose

Communicate the café's core values.

---

## Business Goal

Build trust.

Differentiate the brand.

---

## User Goal

Understand what makes Ember & Oak different.

---

## Content

Heading

Why Ember & Oak?

Four Feature Cards

☕

Locally Sourced Beans

🌿

Freshly Brewed Daily

🤝

Warm Filipino Hospitality

🏡

A Cozy Place to Gather

---

## Components

Section Header

Feature Cards

---

## Desktop

4-column layout

---

## Tablet

2x2 grid

---

## Mobile

Stacked Cards

---

## Animations

Reveal on Scroll

Hover

Icon Animation

---

## Accessibility

Icons hidden from screen readers.

Proper heading order.

---

## JavaScript

Scroll Reveal

---

## Future Backend

Static

CMS editable later

---

# Section 05
# Best Sellers

---

## Purpose

Provide social proof by highlighting the café's most popular drinks.

---

## Business Goal

Increase purchase confidence.

---

## User Goal

Know what customers love.

---

## Content

Heading

Customer Favorites

Drink Cards

Top 6

Badges

Best Seller

Most Ordered

---

## Components

Drink Cards

Badges

CTA

---

## Desktop

3-column grid

---

## Tablet

2-column grid

---

## Mobile

Carousel

---

## Animations

Hover

Image Zoom

Badge Animation

---

## Accessibility

Large tap targets.

Readable prices.

---

## JavaScript

Future

Popularity sorting

Dynamic ranking

---

## Future Backend

menu_items

is_bestseller=true

---

# Section 06
# Seasonal Specials

---

## Purpose

Promote limited-time drinks and pastries.

Creates urgency and encourages repeat visits.

---

## Business Goal

Increase seasonal sales.

Promote new menu items.

---

## User Goal

Discover what's new.

---

## Content

Heading

Seasonal Specials

Description

Limited-time handcrafted creations inspired by the flavors of the season.

Example Items

Bibingka Latte

Ube White Mocha

Mango Espresso Tonic

Calamansi Cold Brew

---

## Components

Section Header

Seasonal Cards

Countdown Badge (Future)

CTA

---

## Desktop

4-card layout

---

## Tablet

2-column layout

---

## Mobile

Horizontal swipe

---

## Animations

Fade

Hover

Ribbon animation

---

## Accessibility

Badges announced.

Images have alt text.

---

## JavaScript

Seasonal countdown

Auto-expiration

Future promotional banner

---

## Future Backend

seasonal_campaigns

menu_items

---

# Home Page Flow

Visitor lands on:

↓

Hero

↓

Signature Drinks

↓

Philippine Coffee

↓

Why Ember & Oak

↓

Best Sellers

↓

Seasonal Specials

↓

(Continues in Part 1C)

---

**End of Part 1B**

# 03_PAGE_SPECIFICATIONS_PART_1C.md

# Ember & Oak Coffee Co.
## Home Page Specifications
### Part 1C

---

# Home Page (Continued)

This document completes the Home Page specification by documenting the remaining sections and summarizing the complete user experience.

---

# Section 07
# Customer Reviews

---

## Purpose

Customer reviews provide social proof and help build trust with first-time visitors.

Rather than simply displaying ratings, this section communicates that Ember & Oak consistently delivers a memorable coffee experience.

---

## Business Goal

- Build credibility
- Encourage first visits
- Reinforce product quality
- Increase visitor confidence

---

## User Goal

Visitors should think:

> "People genuinely enjoy coming here."

---

## Content

### Section Heading

Loved by Our Community

### Supporting Text

See why our guests keep coming back for handcrafted coffee, warm hospitality, and a cozy atmosphere.

---

### Review Cards

Each review contains:

- Customer Name
- Optional Avatar
- 5-Star Rating
- Short Review
- Visit Date (optional)

Example Reviews

★★★★★

*"The Kapeng Barako was incredible! Finally a café that celebrates local beans."*

—

★★★★★

*"The atmosphere is perfect for working remotely. Great coffee and amazing staff!"*

—

★★★★★

*"The Honey Cinnamon Latte is my new favorite."*

---

## Components Used

- Section Header
- Review Card
- Rating Stars
- Optional Navigation Controls

---

## Desktop Layout

Three-column card layout

```
Review
Review
Review
```

---

## Tablet Layout

Two-column responsive grid

---

## Mobile Layout

Horizontal swipe carousel

---

## Visual Style

Background

Warm cream

Cards

Soft shadows

Rounded corners

Large quotation marks

---

## Animations

- Fade on scroll
- Hover lift
- Slight card elevation

---

## Accessibility

- Star ratings announced
- Reviews remain readable
- High contrast text
- Keyboard navigation supported

---

## JavaScript

Future

- Carousel
- Auto-slide
- Manual controls

---

## Future Backend

customer_reviews

Fields

- name
- rating
- review
- avatar
- approved
- featured

---

# Section 08
# Instagram Gallery

---

## Purpose

Show real café moments and encourage social engagement.

---

## Business Goal

- Increase Instagram followers
- Showcase café atmosphere
- Build authenticity

---

## User Goal

Visitors should imagine themselves inside the café.

---

## Content

Section Heading

Moments at Ember & Oak

Description

Coffee, conversations, and cozy corners—shared by our community.

Gallery

9 Square Images

Examples

Coffee

Latte Art

Interior

Pastries

Friends

Workspace

Outdoor Seating

Barista

Seasonal Drinks

---

## Components

Gallery Cards

Instagram Button

---

## Desktop Layout

3 × 3 Masonry Grid

---

## Tablet Layout

3-column responsive grid

---

## Mobile Layout

2-column grid

---

## Animations

Image Zoom

Hover Overlay

Fade

---

## Accessibility

Images require descriptive alt text.

Decorative overlays hidden.

---

## JavaScript

Future

Instagram Feed

Lightbox

Lazy Loading

---

## Future Backend

Instagram API

Gallery CMS

Cloud Storage

---

# Section 09
# Visit Us Preview

---

## Purpose

Encourage visitors to plan a visit.

---

## Business Goal

Increase physical store traffic.

---

## User Goal

Learn where the café is located.

---

## Content

Heading

Visit Ember & Oak

Description

We're located in San Jose del Monte, Bulacan.

Come enjoy handcrafted coffee in a warm neighborhood setting.

Information

Address

Business Hours

Phone

Email

Mini Map

Primary Button

Visit Us

---

## Components

Section Header

Location Card

Button

Mini Map

---

## Desktop Layout

```
Map

Information
```

---

## Tablet Layout

Stacked columns

---

## Mobile Layout

Map

↓

Information

↓

Button

---

## Animations

Fade

Map Reveal

Button Hover

---

## Accessibility

Map includes alternative address text.

Business hours readable.

Buttons labeled.

---

## JavaScript

Future

Google Maps

Directions

Store Status

Open / Closed

---

## Future Backend

store_locations

business_hours

---

# Section 10
# CTA Banner

---

## Purpose

Provide one final opportunity for visitors to take action.

---

## Business Goal

Increase conversions.

---

## User Goal

Decide what to do next.

---

## Content

Headline

Ready for Your Next Favorite Cup?

Supporting Text

Visit Ember & Oak today and discover handcrafted coffee inspired by the Philippines.

Primary Button

Explore Menu

Secondary Button

Visit Us

---

## Components

CTA Banner

Buttons

Background Image

---

## Visual Style

Warm brown background

Coffee beans

Subtle texture

---

## Desktop Layout

Centered

Large CTA

---

## Tablet Layout

Centered

---

## Mobile Layout

Stack vertically

Buttons full width

---

## Animations

Fade

Button Hover

Background Zoom

---

## Accessibility

Clear heading

Readable contrast

Large touch targets

---

## JavaScript

Future

CTA Analytics

A/B Testing

---

## Future Backend

CMS

Editable CTA

---

# Section 11
# Footer

---

## Purpose

Provide persistent navigation and business information.

---

## Business Goal

Improve usability.

Support SEO.

Increase navigation.

---

## User Goal

Find important information quickly.

---

## Content

Logo

Tagline

Navigation

Business Hours

Address

Phone

Email

Newsletter Signup

Social Media

Copyright

---

## Components

Footer Navigation

Newsletter

Social Icons

Contact Block

---

## Desktop Layout

Four Columns

```
Logo

Navigation

Business Info

Newsletter
```

---

## Tablet Layout

Two Columns

---

## Mobile Layout

Single Column

---

## Accessibility

Semantic footer

Keyboard navigation

Readable links

---

## JavaScript

Newsletter

---

## Future Backend

newsletter_subscribers

business_hours

store_locations

---

# Home Page User Journey

```
Announcement

↓

Navigation

↓

Hero

↓

Featured Signature Drinks

↓

Discover Philippine Coffee

↓

Why Ember & Oak?

↓

Best Sellers

↓

Seasonal Specials

↓

Customer Reviews

↓

Instagram Gallery

↓

Visit Us Preview

↓

CTA Banner

↓

Footer
```

---

# Home Page Performance Guidelines

## Images

- WebP format
- Responsive images
- Lazy-load below the fold
- Hero image preloaded

---

## JavaScript

Load only when needed.

Use Intersection Observer for:

- Scroll Reveal
- Lazy Images

---

## CSS

Critical CSS first.

Component CSS modular.

---

# Home Page Accessibility Checklist

✓ One H1

✓ Logical heading order

✓ Keyboard navigation

✓ Focus indicators

✓ Proper button labels

✓ Alt text

✓ Color contrast AA+

✓ Reduced motion support

✓ Semantic HTML

✓ ARIA only when necessary

---

# Home Page SEO Checklist

Primary Keywords

- Coffee Shop San Jose del Monte
- Specialty Coffee Bulacan
- Philippine Coffee
- Kapeng Barako
- Café Bulacan

Meta Title

Ember & Oak Coffee Co. | Your Local Coffee Haven

Meta Description

Experience handcrafted coffee made with locally sourced Philippine beans in the heart of San Jose del Monte, Bulacan.

Schema Opportunities

- Local Business
- Restaurant
- Café
- FAQ
- Breadcrumb
- Article (Journal)

---

# Home Page Future Backend Integration

| Section | Future Data Source |
|---------|-------------------|
| Hero | CMS |
| Featured Drinks | menu_items |
| Philippine Coffee | coffee_origins |
| Best Sellers | menu_items |
| Seasonal Specials | seasonal_campaigns |
| Reviews | customer_reviews |
| Gallery | gallery_images |
| Visit Preview | store_locations |
| Business Hours | business_hours |
| CTA | CMS |
| Footer | site_settings |

---

# Home Page Success Metrics

The Home Page should successfully encourage visitors to:

✓ Explore the Menu

✓ Learn about Philippine Coffee

✓ Discover Signature Drinks

✓ Read Customer Reviews

✓ View the Location

✓ Join the Newsletter

✓ Follow Social Media

✓ Visit the Café

---

# Developer Notes

The Home Page establishes the visual language for the entire Ember & Oak website.

Every subsequent page should inherit:

- Typography
- Spacing
- Color System
- Component Library
- Animation System
- Responsive Behavior

No page should introduce new interaction patterns unless they are documented in future specifications.

---

# Part 1 Completion Summary

Part 1 consists of:

### Part 1A

- Cover Page
- Document Purpose
- Design Philosophy
- Documentation Standards
- Naming Conventions
- Component References

### Part 1B

- Hero
- Featured Signature Drinks
- Discover Philippine Coffee
- Why Ember & Oak?
- Best Sellers
- Seasonal Specials

### Part 1C

- Customer Reviews
- Instagram Gallery
- Visit Us Preview
- CTA Banner
- Footer
- Home Page Summary

The Home Page is now fully documented and ready for UI design and frontend implementation.

---

**End of 03_PAGE_SPECIFICATIONS_PART_1C.md**

# 03_PAGE_SPECIFICATIONS_PART_2.md

# Ember & Oak Coffee Co.
## Menu Page Specifications
### Part 2

---

# Menu Page Overview

## Page Purpose

The Menu page is the primary product catalog of Ember & Oak Coffee Co.

Unlike a traditional restaurant menu, this page is designed to tell a story through handcrafted beverages, locally sourced Philippine coffee, and carefully curated food selections.

Visitors should not simply browse products—they should discover the café's identity through every menu category.

---

## Business Objectives

- Showcase the complete menu
- Promote signature drinks
- Educate customers about Philippine coffee
- Encourage in-store purchases
- Highlight seasonal offerings
- Prepare for future online ordering

---

## Primary User Goals

Visitors should be able to:

- Browse every menu category
- Learn about specialty coffee
- Compare beverages
- Discover local coffee beans
- View prices
- Find best sellers
- Learn flavor profiles

---

# Section 01
# Menu Hero

---

## Purpose

Introduce the Menu page while reinforcing Ember & Oak's premium identity.

---

## Business Goal

Transition visitors from the Homepage into product exploration.

---

## User Goal

Understand what is available before browsing.

---

## Content

### Eyebrow

Freshly Crafted Every Day

### Heading (H1)

Our Menu

### Description

From handcrafted espresso drinks to locally sourced Philippine coffee and freshly baked pastries, every item is thoughtfully prepared to bring comfort in every cup.

---

## Visual Assets

- Coffee beans
- Espresso machine
- Latte art
- Wooden countertop

---

## Components

- Navigation
- Hero
- Breadcrumb
- CTA

---

## Layout

Desktop

Large hero image with centered content.

Tablet

Reduced hero height.

Mobile

Compact hero with stacked text.

---

## Animations

- Fade
- Background Zoom
- Button Hover

---

## Accessibility

- One H1
- Decorative imagery hidden
- Proper heading hierarchy

---

## Future Backend

CMS Hero

---

# Section 02
# Menu Category Navigation

---

## Purpose

Allow visitors to jump quickly between menu sections.

---

## Categories

- Signature Drinks
- Philippine Coffee Collection
- Espresso Classics
- Cold Brews
- Non-Coffee
- Freshly Baked
- Cakes & Desserts
- Seasonal Specials

---

## Components

Category Pills

Sticky Navigation

---

## Desktop

Horizontal navigation bar.

---

## Mobile

Horizontal scrolling chips.

---

## JavaScript

Smooth scrolling

Active category highlighting

Future filtering

---

## Backend

menu_categories

---

# Section 03
# Signature Drinks

---

## Purpose

Showcase Ember & Oak's exclusive beverages.

---

## Business Goal

Differentiate the café from competitors.

---

## Featured Drinks

- Ember Latte
- Oak Mocha
- Spanish Latte
- Honey Cinnamon Latte

---

## Card Content

Each card contains

- Drink Image
- Name
- Description
- Price
- Badges

---

## Badges

- Bestseller
- New
- Staff Pick

---

## Components

Drink Card

Section Header

Badge

---

## Desktop

2x2 Grid

---

## Mobile

Carousel

---

## Animations

Hover Lift

Image Zoom

---

## JavaScript

Quick View Modal

Favorite (Future)

---

## Backend

menu_items

---

# Section 04
# Philippine Coffee Collection

---

## Purpose

Celebrate locally sourced Philippine coffee.

---

## Business Goal

Promote local farmers.

Educate visitors.

Differentiate the brand.

---

## Coffee Collection

Kapeng Barako

Sagada Pour Over

Benguet Arabica

Bukidnon Brew

Mt. Apo Roast

---

## Card Information

- Province
- Bean Variety
- Roast Level
- Flavor Notes
- Brewing Method

---

## Components

Coffee Origin Cards

---

## Desktop

Five-column grid

---

## Mobile

Horizontal cards

---

## JavaScript

Coffee Details Modal

Future Interactive Map

---

## Backend

coffee_origins

---

# Section 05
# Espresso Classics

---

## Purpose

Offer familiar drinks for every coffee lover.

---

## Drinks

Espresso

Americano

Cappuccino

Flat White

Cafe Latte

---

## Components

Drink Cards

---

## JavaScript

Search

Sort

---

## Backend

menu_items

---

# Section 06
# Cold Brews & Iced Coffee

---

## Purpose

Highlight refreshing beverages suited to the Philippine climate.

---

## Drinks

Vanilla Cold Brew

Sea Salt Latte

Iced Barako Latte

Caramel Cold Brew

---

## Components

Drink Cards

Seasonal Badge

---

## Layout

Responsive Grid

---

## Backend

menu_items

---

# Section 07
# Non-Coffee

---

## Purpose

Offer beverages for non-coffee drinkers.

---

## Drinks

Matcha Latte

Ube Latte

Tablea Chocolate

Strawberry Milk

Calamansi Sparkler

---

## Components

Drink Cards

---

## Backend

menu_items

---

# Section 08
# Freshly Baked

---

## Purpose

Promote food pairings.

---

## Products

Croissant

Ensaymada

Pandesal Sandwich

Spanish Bread

Banana Loaf

---

## Components

Food Cards

---

## JavaScript

Future Pairing Suggestions

---

## Backend

menu_items

---

# Section 09
# Cakes & Desserts

---

## Purpose

Complete the café dining experience.

---

## Products

Ube Cheesecake

Mango Float

Leche Flan Cheesecake

Silvanas

---

## Components

Dessert Cards

---

## Backend

menu_items

---

# Section 10
# Seasonal Specials

---

## Purpose

Create urgency through limited-time offerings.

---

## Example Items

Bibingka Latte

Ube White Mocha

Mango Espresso Tonic

Calamansi Cold Brew

---

## Components

Seasonal Cards

Countdown Badge (Future)

---

## JavaScript

Automatic expiration

Countdown

---

## Backend

seasonal_campaigns

---

# Section 11
# Menu FAQ

---

## Purpose

Answer common customer questions.

---

## Questions

Do you offer dairy-free milk?

Are your beans locally sourced?

Do you offer decaf?

Are pastries baked daily?

---

## Components

Accordion

---

## JavaScript

Accordion

---

## Backend

faq_items

---

# Section 12
# Call-to-Action

---

## Heading

Visit Ember & Oak Today

---

## Description

Experience our handcrafted drinks and discover the rich flavors of Philippine coffee.

---

## Buttons

Visit Us

Order Ahead

---

## Components

CTA Banner

Buttons

---

## Backend

CMS

---

# Section 13
# Footer

Uses the shared Footer component documented in Home Page specifications.

---

# Menu Page User Journey

Navigation

↓

Hero

↓

Category Navigation

↓

Signature Drinks

↓

Philippine Coffee Collection

↓

Espresso Classics

↓

Cold Brews

↓

Non-Coffee

↓

Freshly Baked

↓

Desserts

↓

Seasonal Specials

↓

FAQ

↓

CTA

↓

Footer

---

# JavaScript Features

Current

- Sticky category navigation
- Smooth scrolling
- Scroll reveal

Future

- Search
- Filter
- Quick View
- Favorite Drinks
- Nutrition Modal
- Allergy Filter
- Online Ordering

---

# Accessibility Checklist

✓ Semantic headings

✓ Keyboard navigation

✓ Alt text

✓ Focus indicators

✓ Large tap targets

✓ Screen-reader friendly cards

✓ Proper accordion behavior

✓ Reduced motion support

---

# SEO Strategy

Primary Keywords

- Coffee Menu
- Specialty Coffee
- Kapeng Barako
- Philippine Coffee
- Coffee Shop Bulacan

Schema

- Restaurant Menu
- Menu Items
- FAQ

---

# Future Backend Integration

| Section | Future Table |
|----------|--------------|
| Categories | menu_categories |
| Drinks | menu_items |
| Philippine Coffee | coffee_origins |
| Seasonal Specials | seasonal_campaigns |
| FAQ | faq_items |
| CTA | cms_pages |

---

# Future Enhancements

- Online Ordering
- Drink Customization
- Nutritional Information
- Customer Favorites
- Loyalty Discounts
- Inventory Availability
- Dynamic Pricing
- Mobile Ordering
- Pickup Scheduling
- QR Code Menu

---

# Developer Notes

The Menu page should remain data-driven. All menu items should be rendered from structured JavaScript objects during the portfolio phase and later migrated to Supabase or another backend without requiring changes to the UI.

Every drink card, food card, and coffee origin card should use reusable components from the UI Component Library to ensure consistency across future pages and projects.

---

**End of 03_PAGE_SPECIFICATIONS_PART_2.md**

# 03_PAGE_SPECIFICATIONS_PART_3.md

# Ember & Oak Coffee Co.
## Our Story Page Specifications
### Part 3

---

# Our Story Page Overview

## Page Purpose

The **Our Story** page introduces the people, philosophy, and passion behind Ember & Oak Coffee Co.

Rather than functioning as a traditional "About Us" page, this page tells a story that connects visitors emotionally with the café, highlights Filipino coffee culture, and builds trust through authenticity.

Visitors should leave with the feeling that Ember & Oak is more than a coffee shop—it is a community built around craftsmanship, local farmers, and meaningful experiences.

---

# Business Objectives

- Build trust
- Humanize the brand
- Promote Philippine coffee
- Highlight sustainability
- Encourage community engagement
- Reinforce the café's mission and values

---

# Primary User Goals

Visitors should:

- Learn the story behind Ember & Oak
- Understand the café's mission
- Discover why Philippine coffee is important
- Feel connected to the brand
- Become motivated to visit

---

# Section 01
# Hero

---

## Purpose

Introduce the story behind Ember & Oak.

---

## Business Goal

Transition visitors from products into the brand's identity.

---

## User Goal

Understand that Ember & Oak is built around people, community, and local coffee.

---

## Content

### Eyebrow

Every Great Cup Has a Story

### Heading (H1)

Our Story

### Description

Ember & Oak Coffee Co. was founded with one simple belief—that great coffee has the power to bring people together.

Inspired by Filipino hospitality and the country's rich coffee heritage, we created a warm neighborhood café where every guest feels at home.

---

## Components

- Navigation
- Hero
- Breadcrumb
- CTA

---

## Visual Assets

- Cozy café interior
- Coffee roasting
- Barista preparing espresso

---

## Layout

Desktop

Split layout

Text left

Image right

Tablet

Balanced layout

Mobile

Stack vertically

---

## Animations

- Fade
- Image Zoom
- Scroll Indicator

---

## Accessibility

- One H1
- Decorative imagery hidden
- Proper heading hierarchy

---

## Future Backend

CMS Hero

---

# Section 02
# Our Beginning

---

## Purpose

Share the fictional origin of Ember & Oak.

---

## Business Goal

Create emotional connection.

---

## User Goal

Learn why the café was created.

---

## Content

Describe how Ember & Oak was inspired by:

- Filipino hospitality
- Local coffee farms
- Neighborhood cafés
- Bringing people together

---

## Components

- Section Header
- Story Block
- Feature Image

---

## Layout

Alternating text and image.

---

## Animations

Scroll Reveal

---

## Future Backend

CMS Story Content

---

# Section 03
# Mission & Vision

---

## Purpose

Communicate the long-term purpose of the café.

---

## Mission

To serve handcrafted coffee using locally sourced Philippine beans while creating meaningful moments for every guest.

---

## Vision

To become San Jose del Monte's favorite neighborhood coffee destination known for exceptional coffee, warm hospitality, and community connection.

---

## Components

Mission Card

Vision Card

---

## Layout

Desktop

Two-column cards

Tablet

Stacked

Mobile

Single column

---

## Future Backend

CMS Editable Content

---

# Section 04
# Core Values

---

## Purpose

Highlight the principles that guide every decision.

---

## Values

☕

Quality in Every Cup

🌱

Support Local Farmers

🤝

Community First

❤️

Warm Filipino Hospitality

🌍

Sustainability

✨

Continuous Craftsmanship

---

## Components

Value Cards

Icons

---

## Layout

3 × 2 Grid

---

## Animations

Card Hover

Reveal

---

## Future Backend

CMS

---

# Section 05
# From Philippine Farms to Your Cup

---

## Purpose

Educate visitors about the origins of Ember & Oak's coffee.

---

## Business Goal

Promote locally sourced beans.

Differentiate the café.

Support farmers.

---

## Coffee Regions

### Benguet

Bright acidity

Chocolate notes

---

### Sagada

Floral aroma

Balanced sweetness

---

### Batangas

Kapeng Barako

Bold

Earthy

Smoky

---

### Bukidnon

Medium body

Nutty

Chocolate

---

### Mt. Apo

Smooth

Fruity

Balanced

---

### Kalinga

Nutty

Caramel

Rich aroma

---

## Components

Coffee Origin Cards

Map Illustration

---

## Desktop

Six Cards

---

## Tablet

Three by Two Grid

---

## Mobile

Horizontal Cards

---

## JavaScript

Future

Interactive Map

Coffee Details Modal

---

## Backend

coffee_origins

---

# Section 06
# Sustainability

---

## Purpose

Demonstrate Ember & Oak's environmental commitment.

---

## Topics

- Locally sourced beans
- Reduced plastic usage
- Recyclable packaging
- Community partnerships
- Responsible sourcing

---

## Components

Feature Cards

Icons

---

## Future Backend

CMS

---

# Section 07
# Meet Our Team

---

## Purpose

Humanize the café.

---

## Team Members

Founder

Head Barista

Pastry Chef

Community Manager

---

## Card Information

Photo

Name

Role

Short Biography

Favorite Drink

---

## Components

Team Cards

---

## Layout

Desktop

Four-column grid

Tablet

Two-column grid

Mobile

Single column

---

## Backend

team_members

---

# Section 08
# Community

---

## Purpose

Show Ember & Oak's involvement within San Jose del Monte.

---

## Examples

Coffee Workshops

Open Mic Nights

Local Artist Exhibits

Charity Events

Coffee Appreciation Sessions

---

## Components

Event Cards

Gallery

---

## Future Backend

events

---

# Section 09
# Gallery

---

## Purpose

Provide a visual story.

---

## Images

Coffee Preparation

Interior

Pastries

Customers

Latte Art

Coffee Beans

---

## Components

Gallery Grid

Lightbox (Future)

---

## JavaScript

Future

Lightbox

Lazy Loading

---

## Backend

gallery_images

---

# Section 10
# Call-to-Action

---

## Heading

Come Experience Ember & Oak

---

## Description

Whether you're meeting friends, catching up on work, or simply enjoying a quiet cup of coffee, we'd love to welcome you.

---

## Buttons

Visit Us

Explore Menu

---

## Components

CTA Banner

Buttons

---

## Backend

CMS

---

# Section 11
# Footer

Uses the shared Footer component.

---

# Our Story User Journey

Navigation

↓

Hero

↓

Our Beginning

↓

Mission & Vision

↓

Core Values

↓

Philippine Coffee Origins

↓

Sustainability

↓

Meet Our Team

↓

Community

↓

Gallery

↓

CTA

↓

Footer

---

# Accessibility Checklist

✓ Semantic headings

✓ One H1

✓ Alt text

✓ Keyboard navigation

✓ Accessible cards

✓ Focus indicators

✓ Color contrast

✓ Reduced motion

---

# SEO Strategy

Primary Keywords

- About Ember & Oak
- Philippine Coffee
- Specialty Coffee Philippines
- Coffee Shop Bulacan
- Local Coffee Farmers

Schema

- Local Business
- Organization
- About Page
- Image Gallery

---

# Future Backend Integration

| Section | Future Table |
|----------|--------------|
| Hero | cms_pages |
| Story | cms_pages |
| Mission & Vision | cms_pages |
| Core Values | cms_pages |
| Coffee Origins | coffee_origins |
| Sustainability | cms_pages |
| Team | team_members |
| Community | events |
| Gallery | gallery_images |
| CTA | cms_pages |

---

# Future Enhancements

- Interactive Philippine Coffee Map
- Timeline Animation
- Meet the Farmer Profiles
- Behind-the-Scenes Videos
- Coffee Processing Journey
- Sustainability Dashboard
- Community Event Calendar

---

# Developer Notes

The Our Story page is intentionally narrative-driven. It should rely heavily on typography, imagery, and whitespace to create a calm reading experience rather than overwhelming visitors with dense blocks of text.

Alternating layouts, subtle scroll animations, and reusable components should be used consistently throughout the page.

All content should be editable in a future CMS or Supabase backend without requiring structural changes to the frontend.

---

**End of 03_PAGE_SPECIFICATIONS_PART_3.md**

# 03_PAGE_SPECIFICATIONS_PART_4.md

# Ember & Oak Coffee Co.
## Visit Us Page Specifications
### Part 4

---

# Visit Us Page Overview

## Page Purpose

The Visit Us page provides everything a visitor needs to confidently plan a trip to Ember & Oak Coffee Co.

Rather than acting as a simple contact page, this page should reassure visitors by presenting location details, business hours, amenities, directions, frequently asked questions, and multiple ways to connect with the café.

The page should reduce uncertainty and make visiting Ember & Oak effortless.

---

# Business Objectives

- Increase foot traffic
- Improve customer confidence
- Provide accurate business information
- Encourage inquiries
- Promote newsletter subscriptions
- Prepare for future reservations

---

# Primary User Goals

Visitors should be able to:

- Find the café easily
- Know when the café is open
- Contact the café
- Understand available amenities
- Ask questions
- Plan their visit

---

# Section 01
# Hero

---

## Purpose

Introduce the Visit Us page and encourage guests to stop by.

---

## Business Goal

Create excitement about visiting the café.

---

## User Goal

Quickly understand where Ember & Oak is located.

---

## Content

### Eyebrow

We'd Love to See You

### Heading (H1)

Visit Ember & Oak

### Description

Whether you're meeting friends, working remotely, or enjoying a quiet cup of coffee, our doors are always open.

---

## Components

- Navigation
- Hero
- Breadcrumb

---

## Visual Assets

- Exterior café photo
- Entrance signage
- Coffee cup on outdoor table

---

## Layout

Desktop

Split Layout

Tablet

Balanced Layout

Mobile

Stacked

---

## Animations

- Fade
- Image Zoom
- Button Hover

---

## Accessibility

- One H1
- Decorative imagery hidden
- Proper heading hierarchy

---

## Future Backend

CMS Hero

---

# Section 02
# Store Information

---

## Purpose

Display essential business details.

---

## Business Goal

Reduce customer uncertainty.

---

## Content

Store Name

Ember & Oak Coffee Co.

Address

Fictional Address

San Jose del Monte, Bulacan

Phone

Email

Website

---

## Components

Location Card

Icons

Buttons

---

## Desktop

Information beside map.

---

## Tablet

Stacked layout.

---

## Mobile

Single column.

---

## Future Backend

store_locations

---

# Section 03
# Business Hours

---

## Purpose

Display operating hours clearly.

---

## Content

| Day | Hours |
|------|-------|
| Monday | 7:00 AM – 9:00 PM |
| Tuesday | 7:00 AM – 9:00 PM |
| Wednesday | 7:00 AM – 9:00 PM |
| Thursday | 7:00 AM – 9:00 PM |
| Friday | 7:00 AM – 10:00 PM |
| Saturday | 8:00 AM – 10:00 PM |
| Sunday | 8:00 AM – 8:00 PM |

---

## Components

Business Hours Table

Open / Closed Badge

---

## Future Features

- Live Open Status
- Holiday Hours
- Special Events

---

## Backend

business_hours

---

# Section 04
# Interactive Map

---

## Purpose

Help visitors easily locate the café.

---

## Business Goal

Increase successful visits.

---

## Content

Embedded Google Map

Directions Button

Parking Information

Nearby Landmarks

---

## Components

Map

Location Card

Buttons

---

## Layout

Desktop

Map Left

Details Right

---

## Mobile

Map

↓

Information

↓

Directions

---

## Accessibility

Provide address text outside the map.

---

## Future Backend

store_locations

---

# Section 05
# Café Amenities

---

## Purpose

Highlight what visitors can expect.

---

## Business Goal

Differentiate Ember & Oak from competitors.

---

## Amenities

- Free Wi-Fi
- Charging Stations
- Air Conditioned
- Outdoor Seating
- Pet-Friendly Patio
- Family Friendly
- Remote Work Friendly
- Wheelchair Accessible

---

## Components

Amenity Cards

Icons

---

## Layout

Desktop

4-column Grid

Tablet

2-column Grid

Mobile

Stacked Cards

---

## Backend

store_amenities

---

# Section 06
# Contact Form

---

## Purpose

Allow visitors to send inquiries.

---

## Business Goal

Generate leads.

Provide customer support.

---

## Fields

- Full Name
- Email
- Phone (Optional)
- Inquiry Type
- Message

Submit Button

---

## Validation

Required Fields

Email Format

Message Length

---

## Components

Form

Input Fields

Textarea

Button

---

## JavaScript

Validation

Loading State

Toast Notification

---

## Backend

contact_inquiries

---

# Section 07
# Frequently Asked Questions

---

## Purpose

Answer common customer questions.

---

## Questions

Do you offer Wi-Fi?

Are pets allowed?

Do you accept reservations?

Do you have parking?

Can I work inside the café?

Do you offer dairy-free milk?

---

## Components

Accordion

---

## JavaScript

Accordion

---

## Backend

faq_items

---

# Section 08
# Follow Us

---

## Purpose

Encourage ongoing engagement.

---

## Platforms

Instagram

Facebook

TikTok

---

## Components

Social Cards

Buttons

---

## Future Backend

social_links

---

# Section 09
# Newsletter

---

## Purpose

Encourage repeat engagement.

---

## Heading

Stay Connected

---

## Description

Be the first to know about seasonal drinks, workshops, and community events.

---

## Components

Newsletter Form

---

## Backend

newsletter_subscribers

---

# Section 10
# CTA Banner

---

## Heading

See You Soon!

---

## Description

We can't wait to welcome you to Ember & Oak.

---

## Buttons

Explore Menu

Read Our Story

---

## Components

CTA Banner

Buttons

---

## Backend

CMS

---

# Section 11
# Footer

Uses the shared Footer component.

---

# Visit Us User Journey

Navigation

↓

Hero

↓

Store Information

↓

Business Hours

↓

Interactive Map

↓

Amenities

↓

Contact Form

↓

FAQ

↓

Social Media

↓

Newsletter

↓

CTA

↓

Footer

---

# JavaScript Features

Current

- Contact Form Validation
- Toast Notifications
- FAQ Accordion

Future

- Live Open Status
- Google Maps API
- Directions
- Reservation Form
- Store Occupancy
- Chat Widget

---

# Accessibility Checklist

✓ One H1

✓ Semantic HTML

✓ Accessible Forms

✓ Labels

✓ Keyboard Navigation

✓ Focus Indicators

✓ Accessible Accordion

✓ Map Alternative Text

✓ Reduced Motion

---

# SEO Strategy

Primary Keywords

- Coffee Shop San Jose del Monte
- Café Bulacan
- Coffee Near Me
- Specialty Coffee Philippines

Schema

- LocalBusiness
- Restaurant
- ContactPage
- FAQ

---

# Future Backend Integration

| Section | Future Table |
|----------|--------------|
| Hero | cms_pages |
| Store Information | store_locations |
| Business Hours | business_hours |
| Amenities | store_amenities |
| Contact Form | contact_inquiries |
| FAQ | faq_items |
| Newsletter | newsletter_subscribers |
| Social Links | social_links |
| CTA | cms_pages |

---

# Future Enhancements

- Google Maps Directions API
- Table Reservations
- Event Booking
- Catering Inquiry Form
- Live Chat
- Online Gift Cards
- Loyalty Signup
- Parking Availability
- Holiday Hours
- Multi-Branch Support

---

# Developer Notes

The Visit Us page should prioritize clarity over decoration.

Business information must always remain easy to find, readable, and accessible. Forms should be lightweight, responsive, and fully keyboard accessible.

Future backend integration should allow business hours, contact information, and amenities to be updated without modifying the frontend.

---

**End of 03_PAGE_SPECIFICATIONS_PART_4.md**

# 03_PAGE_SPECIFICATIONS_PART_5.md

# Ember & Oak Coffee Co.
## Journal & Article Specifications
### Part 5

---

# Journal Page Overview

## Page Purpose

The Journal serves as Ember & Oak Coffee Co.'s content hub.

Instead of functioning as a traditional blog, the Journal strengthens the brand by educating visitors about coffee, celebrating Philippine coffee culture, sharing café stories, and building long-term engagement.

It also improves SEO by providing regularly updated content around coffee-related topics.

---

# Business Objectives

- Improve search engine visibility
- Build authority in specialty coffee
- Educate customers
- Promote Philippine coffee culture
- Increase returning visitors
- Support newsletter growth

---

# Primary User Goals

Visitors should be able to:

- Discover interesting coffee articles
- Learn brewing techniques
- Read café stories
- Explore Philippine coffee origins
- Search articles
- Browse categories
- Subscribe for updates

---

# Section 01
# Hero

---

## Purpose

Introduce the Journal and encourage exploration.

---

## Business Goal

Increase article readership.

---

## User Goal

Understand what kind of content the Journal offers.

---

## Content

### Eyebrow

Coffee Stories & Inspiration

### Heading (H1)

The Journal

### Description

Discover stories about coffee, Philippine beans, brewing techniques, café culture, and the people behind every cup.

---

## Components

- Navigation
- Hero
- Breadcrumb

---

## Visual Assets

- Coffee brewing
- Notebook
- Coffee beans
- Café table

---

## Layout

Desktop

Split Hero

Tablet

Balanced Layout

Mobile

Stacked

---

## Animations

Fade

Image Zoom

---

## Accessibility

One H1

Readable typography

---

## Backend

cms_pages

---

# Section 02
# Featured Article

---

## Purpose

Highlight the newest or most important article.

---

## Business Goal

Increase article clicks.

---

## User Goal

Immediately discover the featured story.

---

## Content

Cover Image

Category

Title

Excerpt

Reading Time

Author

Read Article Button

---

## Components

Featured Article Card

---

## Layout

Desktop

Large Feature Card

Tablet

Large Card

Mobile

Full Width

---

## JavaScript

Future

Featured article rotation

---

## Backend

journal_articles

featured=true

---

# Section 03
# Categories

---

## Purpose

Help visitors browse by topic.

---

## Categories

Coffee Knowledge

Philippine Coffee

Brewing Guides

Cafe Lifestyle

Community

Events

Behind the Scenes

Recipes

---

## Components

Category Pills

---

## Layout

Desktop

Horizontal

Mobile

Scrollable Chips

---

## JavaScript

Category Filtering

---

## Backend

article_categories

---

# Section 04
# Search

---

## Purpose

Allow visitors to quickly locate articles.

---

## Search Fields

Search Input

Search Button

Clear Search

---

## Components

Search Form

---

## JavaScript

Live Search

Search Suggestions (Future)

---

## Backend

Full-text Search

---

# Section 05
# Latest Articles

---

## Purpose

Display all published articles.

---

## Card Content

Cover Image

Category

Title

Excerpt

Reading Time

Publish Date

Read More

---

## Components

Article Cards

Pagination

---

## Layout

Desktop

3-column Grid

Tablet

2-column Grid

Mobile

Single Column

---

## Animations

Hover

Image Zoom

Fade

---

## Backend

journal_articles

---

# Section 06
# Philippine Coffee Stories

---

## Purpose

Highlight stories focused on local coffee culture.

---

## Example Articles

The Story Behind Kapeng Barako

Coffee Farms of Benguet

Growing Arabica in Bukidnon

Why Philippine Coffee Matters

---

## Components

Article Cards

---

## Backend

journal_articles

---

# Section 07
# Coffee Tips

---

## Purpose

Provide educational content.

---

## Example Articles

French Press Guide

Espresso Basics

Latte Art

Pour Over Guide

Choosing Coffee Beans

---

## Components

Article Cards

---

## Backend

journal_articles

---

# Section 08
# Newsletter

---

## Purpose

Encourage visitors to subscribe.

---

## Heading

Never Miss a Story

---

## Description

Receive coffee stories, seasonal drinks, and café updates directly in your inbox.

---

## Components

Newsletter Form

---

## Backend

newsletter_subscribers

---

# Section 09
# CTA Banner

---

## Heading

Visit Ember & Oak

---

## Description

Experience the coffee you've been reading about.

---

## Buttons

Explore Menu

Visit Us

---

## Components

CTA Banner

---

## Backend

cms_pages

---

# Section 10
# Footer

Shared Footer Component

---

# Journal User Journey

Navigation

↓

Hero

↓

Featured Article

↓

Categories

↓

Search

↓

Latest Articles

↓

Philippine Coffee Stories

↓

Coffee Tips

↓

Newsletter

↓

CTA

↓

Footer

---

# ARTICLE TEMPLATE

---

# Purpose

Every Journal article follows a standardized layout to ensure consistency throughout the website.

---

# Section 01
# Article Hero

---

## Displays

Featured Image

Category

Title

Publish Date

Reading Time

Author

---

## Components

Article Hero

Breadcrumb

---

## Backend

journal_articles

---

# Section 02
# Article Metadata

---

Displays

Author Avatar

Author Name

Publication Date

Updated Date

Reading Time

Category

Tags

---

## Backend

authors

article_tags

---

# Section 03
# Article Body

---

## Structure

Introduction

Section Headings

Images

Pull Quotes

Lists

Callouts

Conclusion

---

## Typography

H2

H3

Paragraph

Blockquote

Lists

Tables

Code Block (if needed)

---

## Components

Rich Text

Image

Quote

Table

---

## Backend

journal_articles

---

# Section 04
# Article Images

---

Each image contains

Alt Text

Caption

Credit

---

## Future

Image Gallery

Lightbox

---

## Backend

article_images

---

# Section 05
# Related Articles

---

Purpose

Encourage additional reading.

---

Displays

Three Related Articles

---

## Components

Article Cards

---

## Backend

journal_articles

---

# Section 06
# Share Article

---

Buttons

Facebook

Instagram

X

Pinterest

Copy Link

---

## Future

Share Count

---

# Section 07
# Newsletter

---

Purpose

Capture subscribers.

---

Components

Newsletter Form

---

Backend

newsletter_subscribers

---

# Section 08
# Author Bio

---

Displays

Photo

Biography

Favorite Coffee

Social Links

---

Backend

authors

---

# Section 09
# Comments (Future)

---

Purpose

Community Engagement

---

Backend

comments

users

---

# Section 10
# Footer

Shared Footer Component

---

# Article Layout

Navigation

↓

Breadcrumb

↓

Article Hero

↓

Metadata

↓

Article Body

↓

Related Articles

↓

Newsletter

↓

Author

↓

Footer

---

# JavaScript Features

Current

- Search
- Category Filter
- Pagination
- Scroll Reveal

Future

- Reading Progress Bar
- Dark Reading Mode
- Table of Contents
- Estimated Reading Time
- Social Sharing
- Bookmark Article
- Like Article
- Comment System

---

# Accessibility Checklist

✓ Semantic headings

✓ One H1

✓ Proper article landmark

✓ Accessible images

✓ Keyboard navigation

✓ Focus indicators

✓ Readable typography

✓ Color contrast

✓ Reduced motion

---

# SEO Strategy

Primary Keywords

- Philippine Coffee
- Coffee Brewing
- Specialty Coffee
- Coffee Guides
- Café Blog

Schema

- Blog
- BlogPosting
- Article
- Breadcrumb
- Author

---

# Future Backend Integration

| Section | Future Table |
|----------|--------------|
| Hero | cms_pages |
| Featured Article | journal_articles |
| Categories | article_categories |
| Search | Search Service |
| Articles | journal_articles |
| Coffee Stories | journal_articles |
| Coffee Tips | journal_articles |
| Newsletter | newsletter_subscribers |
| Author | authors |
| Images | article_images |
| Related Articles | journal_articles |
| Comments | comments |

---

# Future Enhancements

- AI-powered article recommendations
- Reading progress indicator
- Bookmark articles
- Save for later
- Dark reading mode
- Podcast integration
- Video articles
- Coffee brewing calculators
- Interactive coffee maps
- Author profiles
- Community comments
- Article reactions
- RSS Feed

---

# Developer Notes

The Journal should be fully data-driven. Every article, category, author, and image should be loaded from structured data rather than hardcoded into the page.

The layout should support migration to a CMS or Supabase with minimal frontend changes.

Typography, spacing, and imagery should prioritize readability and a calm reading experience, maintaining consistency with the overall Ember & Oak design system.

---

# Page Specification Completion

The Page Specifications document is now complete.

## Completed Documents

### Part 1A

- Cover Page
- Document Purpose
- Design Philosophy
- Page Standards
- Naming Conventions
- Component References

### Part 1B

- Home Page (Hero → Seasonal Specials)

### Part 1C

- Home Page (Reviews → Footer)

### Part 2

- Menu Page

### Part 3

- Our Story Page

### Part 4

- Visit Us Page

### Part 5

- Journal Page
- Article Template

---

**End of 03_PAGE_SPECIFICATIONS_PART_5.md**