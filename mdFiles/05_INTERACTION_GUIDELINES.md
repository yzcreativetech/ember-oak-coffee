# 05_INTERACTION_GUIDELINES.md

# Ember & Oak Coffee Co.
## Interaction Guidelines
### Part 1 — Interaction Foundations

---

**Project**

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

This document defines how every interactive element behaves throughout the Ember & Oak Coffee Co. website.

While the UI Component Library defines what components look like, and the User Flows document how users move through the website, this document explains how the interface should respond whenever a visitor interacts with it.

Every click, hover, tap, keyboard press, animation, and visual response should feel consistent regardless of the page.

This document establishes interaction standards for:

- Desktop
- Tablet
- Mobile
- Keyboard Navigation
- Screen Readers
- Future Backend Features

---

# Relationship to Other Documents

| Document | Purpose |
|-----------|---------|
| 01 Project Architecture | Overall system architecture |
| 02 UI Component Library | Component design system |
| 03 Page Specifications | Page structure |
| 04 User Flows | User journeys |
| **05 Interaction Guidelines** | Component behavior |

Together these documents define **what the website looks like**, **how users navigate it**, and **how every interaction behaves**.

---

# UX Philosophy

Ember & Oak should feel calm, warm, and effortless to use.

The interface should never compete for the visitor's attention.

Instead, interactions should quietly support the visitor's goals.

Visitors should always feel:

- Confident
- Comfortable
- Guided
- In Control

The interface should never surprise users with unexpected behaviors.

Every interaction should be:

- Predictable
- Smooth
- Helpful
- Consistent

---

# User Experience Objectives

The interaction design should achieve five objectives.

1. Reduce cognitive load

2. Encourage exploration

3. Build confidence

4. Provide immediate feedback

5. Support accessibility

---

# Interaction Principles

These principles apply to every interactive component.

---

# Principle 01
# Simplicity

---

## Definition

Every interaction should require as little effort as possible.

Visitors should immediately understand:

- What is clickable
- What is interactive
- What will happen next

---

## Guidelines

Avoid unnecessary clicks.

Avoid hidden actions.

Avoid complicated menus.

Avoid multiple confirmation dialogs unless required.

---

## Examples

Good

```
Click

↓

Action happens
```

Avoid

```
Click

↓

Popup

↓

Confirmation

↓

Second Confirmation
```

---

## Application

Buttons

Cards

Navigation

Forms

Accordion

Gallery

---

# Principle 02
# Consistency

---

## Definition

Similar actions should always behave the same way.

Buttons should always:

- Animate consistently
- Use the same timing
- Use the same hover behavior
- Use the same focus style

---

## Examples

Primary Button

↓

Always same hover animation

Secondary Button

↓

Always same focus style

Cards

↓

Always lift slightly on hover

---

## Benefits

Visitors learn interactions once.

Future pages become intuitive.

---

# Principle 03
# Immediate Feedback

---

## Definition

Every user action should produce an immediate visual response.

Visitors should never wonder:

"Did my click work?"

---

## Examples

Button Hover

↓

Background changes

↓

Shadow increases

↓

Cursor changes

---

Newsletter Submit

↓

Loading Spinner

↓

Success Toast

---

Accordion

↓

Arrow Rotates

↓

Content Expands

---

Navigation

↓

Current page highlighted

---

## Feedback Types

Visual

Motion

Sound (future)

Text

Status

---

# Principle 04
# Accessibility

---

## Definition

Every interaction must remain usable for everyone.

Accessibility is a design requirement—not a feature.

---

## Requirements

Keyboard navigation

Visible focus

Screen reader compatibility

44×44px touch targets

Readable contrast

Reduced motion support

---

## Examples

Tab

↓

Focus Ring

↓

Enter

↓

Action

---

Screen Reader

↓

Reads Button Label

↓

Action Executes

---

# Principle 05
# Performance

---

## Definition

Interactions should feel responsive without slowing the website.

Animations should enhance usability rather than delay it.

---

## Guidelines

Animations

150–300ms

Avoid blocking JavaScript

Lazy-load below-the-fold content

Avoid layout shifts

---

## Performance Targets

Button Response

<100ms

Hover Animation

≈200ms

Page Transition

≈250ms

Scroll Reveal

≈250ms

---

# Interaction Hierarchy

Not every interaction deserves equal attention.

The interface should establish clear priorities.

---

# Level 01
# Primary Actions

---

## Definition

The most important actions on a page.

These represent the user's primary goal.

---

## Examples

Explore Menu

Visit Us

Read Article

Submit Contact Form

Subscribe

Reserve Table (Future)

Order Ahead (Future)

---

## Visual Treatment

Highest contrast

Largest buttons

Filled style

Prominent placement

---

# Level 02
# Secondary Actions

---

## Definition

Helpful but non-critical actions.

---

## Examples

Learn More

Read Our Story

View Journal

Follow Instagram

Browse Gallery

Back

---

## Visual Treatment

Outline buttons

Ghost buttons

Text links

---

# Level 03
# Passive Interactions

---

## Definition

Interactions that occur naturally while browsing.

They don't require intentional actions.

---

## Examples

Hover

Scroll Reveal

Sticky Navigation

Image Zoom

Parallax

Active Navigation

---

## Purpose

Increase delight

Improve orientation

Guide attention

---

# Level 04
# Informational Feedback

---

## Definition

System responses that communicate status.

---

## Examples

Loading

Success

Warning

Error

Toast

Empty State

Coming Soon

Validation

---

## Purpose

Reduce uncertainty.

Build confidence.

---

# Input Methods

The website should behave consistently regardless of how visitors interact.

---

# Mouse Interaction

---

## Primary Actions

Hover

Click

Double Click (avoid unless necessary)

Right Click (not required)

---

## Hover Behavior

Cursor becomes pointer.

Interactive elements change visually.

Hover should never trigger important actions.

---

## Click Behavior

Immediate visual feedback.

Action executes quickly.

Buttons become pressed.

---

## Mouse Wheel

Scroll page

Trigger scroll animations

Activate sticky navigation

---

# Keyboard Interaction

---

## Purpose

Support visitors who navigate without a mouse.

---

## Navigation

Tab

↓

Move Forward

Shift + Tab

↓

Move Backward

Enter

↓

Activate

Space

↓

Activate Button

Escape

↓

Close Modal

---

## Focus Order

Navigation

↓

Main Content

↓

Sidebar

↓

Footer

---

## Focus Indicators

High contrast outline

Never removed

Visible on every interactive element

---

# Touch Interaction

---

## Devices

Phones

Tablets

Touchscreen laptops

---

## Touch Targets

Minimum

44px × 44px

Recommended

48px × 48px

---

## Tap Behavior

Touch

↓

Visual Feedback

↓

Action

---

## Gestures

Tap

Supported

Swipe

Gallery

Carousel

Pinch

Maps only

Long Press

Avoid

---

## Mobile Considerations

Avoid hover-only interactions.

All hover effects must have touch alternatives.

---

# Screen Reader Interaction

---

## Purpose

Support visitors using assistive technologies.

---

## Requirements

Semantic HTML

Accessible labels

Meaningful headings

Proper landmarks

Descriptive buttons

---

## Example

Button

```
Explore Menu
```

Screen Reader

"Explore Menu, Button"

---

Image

```
Latte Art
```

Screen Reader

"Latte with heart-shaped latte art."

---

Accordion

Reads

Expanded

Collapsed

---

Modal

Reads

Dialog opened

Focus trapped

Escape closes

---

# Global Interaction Rules

These rules apply to every page.

✓ Buttons always provide hover feedback.

✓ Focus indicators are always visible.

✓ Interactive cards respond to hover and touch.

✓ Links are visually distinguishable.

✓ Forms validate before submission.

✓ Errors explain how to recover.

✓ Success messages appear immediately.

✓ Animations never block interaction.

✓ Users should never lose entered data after validation errors.

✓ Every interaction should provide a clear next step.

---

# Interaction Timing Standards

| Interaction | Duration |
|--------------|----------|
| Hover | 150–200 ms |
| Button Press | 100–150 ms |
| Card Hover | 200–250 ms |
| Fade | 250 ms |
| Slide | 250–300 ms |
| Toast | 300 ms |
| Modal Open | 250 ms |
| Modal Close | 200 ms |
| Scroll Reveal | 250 ms |

---

# Developer Notes

This document establishes the interaction language of Ember & Oak Coffee Co.

Every page, component, animation, and future backend feature should follow these standards to provide a cohesive user experience.

Future sections of this document will define the specific behaviors of navigation, buttons, cards, forms, animations, feedback components, and backend-enabled interactions in greater detail.

---

# Part 1 Completion Summary

This section establishes the foundational interaction rules for the project.

## Completed Topics

- Cover Page
- Document Purpose
- UX Philosophy
- Interaction Principles
  - Simplicity
  - Consistency
  - Immediate Feedback
  - Accessibility
  - Performance
- Interaction Hierarchy
  - Primary Actions
  - Secondary Actions
  - Passive Interactions
  - Informational Feedback
- Input Methods
  - Mouse
  - Keyboard
  - Touch
  - Screen Reader
- Global Interaction Rules
- Timing Standards

These guidelines form the basis for all interaction behaviors documented in the remaining parts of **05_INTERACTION_GUIDELINES.md**.

---

**End of Part 1**

# 05_INTERACTION_GUIDELINES.md

# Ember & Oak Coffee Co.
## Interaction Guidelines
### Part 2 — Navigation Interactions

---

# Navigation Overview

## Purpose

Navigation is the backbone of the Ember & Oak user experience.

It should help visitors confidently move throughout the website without becoming lost or overwhelmed.

Navigation should always answer one question:

> **"Where am I, and where can I go next?"**

Every navigation component should behave consistently across all pages and devices.

---

# Navigation Principles

The navigation system should always be:

- Predictable
- Responsive
- Accessible
- Lightweight
- Mobile-first
- Easy to scan

Navigation should never distract from page content.

Instead, it should quietly support exploration.

---

# Navigation Hierarchy

Primary Navigation

↓

Page Navigation

↓

Section Navigation

↓

Footer Navigation

---

# Desktop Navigation

---

## Purpose

Provide immediate access to every major page.

---

## Pages

Home

Menu

Our Story

Visit Us

Journal

---

## Layout

```
--------------------------------------------------------

LOGO

Home  Menu  Our Story  Visit Us  Journal

--------------------------------------------------------
```

---

## Behavior

Visible immediately.

No animation on initial load.

Sticky after scrolling.

Current page highlighted.

---

## Interaction

Hover

↓

Underline Animation

↓

Text Color Transition

↓

Cursor Pointer

---

Click

↓

Navigate

↓

Current Page Active

---

## Hover Behavior

Duration

200ms

Effects

- Underline grows left to right
- Text color transitions
- Cursor becomes pointer

---

## Active State

Current page remains highlighted.

Indicator persists while browsing.

---

## Accessibility

- Semantic `<nav>`
- Keyboard accessible
- Current page uses `aria-current="page"`
- Focus ring visible

---

## JavaScript

Current

- Active page highlighting

Future

- Analytics
- Scroll restoration

---

# Mobile Navigation

---

## Purpose

Provide simple navigation on smaller screens.

---

## Components

Logo

Hamburger Button

Slide-down Menu

Navigation Links

---

## Closed State

```
LOGO               ☰
```

---

## Open State

```
LOGO              ✕

-------------------

Home

Menu

Our Story

Visit Us

Journal

-------------------
```

---

## Interaction

Tap Hamburger

↓

Menu Slides Down

↓

Body Scroll Locked

↓

Menu Opens

---

Tap Close

↓

Menu Closes

↓

Scroll Restored

---

Tap Navigation Link

↓

Menu Closes

↓

Navigate

---

## Animation

Slide Down

250ms

Fade

200ms

---

## Accessibility

Escape closes menu.

Focus trapped inside menu.

Screen reader announces:

"Navigation Menu Open"

---

## JavaScript

Toggle navigation.

Prevent background scrolling.

Restore scroll position.

---

# Sticky Navigation

---

## Purpose

Keep navigation accessible after scrolling.

---

## Trigger

Hero section leaves viewport.

---

## Behavior

```
Page Top

↓

Transparent Navigation

↓

Scroll

↓

Solid Navigation

↓

Sticky Position
```

---

## Visual Changes

Background

Transparent

↓

Warm White

Shadow

None

↓

Soft Shadow

Height

80px

↓

72px

Logo

Slightly smaller

---

## Animation

Fade

200ms

Shadow

150ms

---

## Accessibility

Sticky navigation should never cover page content.

---

## JavaScript

Intersection Observer

---

# Announcement Bar

---

## Purpose

Communicate timely information.

---

## Examples

New Seasonal Drinks

Holiday Hours

Community Events

Special Promotions

---

## Layout

```
--------------------------------------------

☕ New Seasonal Drinks Now Available!

--------------------------------------------
```

---

## Behavior

Visible at page top.

Dismissible (future).

Rotating announcements (future).

---

## Interaction

Hover

↓

Pause Auto Rotation

---

Click CTA

↓

Navigate

---

Close Button

↓

Hide Announcement

↓

Remember Preference

---

## Animation

Slide Down

Fade

---

## Accessibility

Announcements readable by screen readers.

Dismiss button keyboard accessible.

---

## JavaScript

Current

Static announcement

Future

Carousel

Dismiss persistence

Scheduling

---

# Breadcrumb Navigation

---

## Purpose

Help visitors understand their location.

---

## Example

```
Home

>

Journal

>

Brewing Guides

>

French Press Basics
```

---

## Behavior

Each previous level clickable.

Current page not clickable.

---

## Interaction

Hover

↓

Underline

↓

Color Transition

---

Click

↓

Navigate

---

## Accessibility

Uses semantic `<nav>` with `aria-label="Breadcrumb"`.

---

## JavaScript

Not required.

---

# Scroll Indicator

---

## Purpose

Encourage visitors to continue exploring.

---

## Placement

Hero Section

Bottom Center

---

## Layout

```
↓

Scroll to Explore
```

---

## Behavior

Visible only while Hero is in viewport.

---

## Interaction

Visitor Scrolls

↓

Indicator Fades

↓

Hidden

---

Visitor Returns to Top

↓

Indicator Appears

---

## Animation

Bounce

Fade

Duration

250ms

---

## Accessibility

Decorative.

Hidden from screen readers.

---

## JavaScript

Intersection Observer

---

# Section Navigation

---

## Purpose

Help visitors navigate long pages.

Used primarily on:

- Menu
- Journal
- Future Dashboard

---

## Example

```
Signature Drinks

Philippine Coffee

Espresso

Cold Brews

Desserts
```

---

## Desktop

Horizontal navigation.

Sticky while scrolling.

---

## Mobile

Horizontal swipe chips.

---

## Interaction

Click Category

↓

Smooth Scroll

↓

Active Category Updates

---

## Active State

Current section highlighted.

Previous section deactivated.

---

## Animation

Smooth Scroll

300ms

Indicator Slide

200ms

---

## Accessibility

Keyboard accessible.

Active section announced.

---

## JavaScript

Smooth scrolling.

Intersection Observer.

Active section detection.

---

# Navigation Loading Behavior

---

## Initial Load

Logo

↓

Navigation

↓

Hero

---

## Page Transition

Current Page

↓

Fade

↓

Next Page

↓

Scroll to Top

---

## Future SPA Behavior

Navigation remains persistent.

Content swaps dynamically.

---

# Responsive Navigation Matrix

| Feature | Desktop | Tablet | Mobile |
|----------|----------|---------|---------|
| Navigation Bar | ✓ | ✓ | ✓ |
| Sticky Navigation | ✓ | ✓ | ✓ |
| Hamburger Menu | ✗ | ✓ | ✓ |
| Breadcrumbs | ✓ | ✓ | ✓ |
| Scroll Indicator | ✓ | ✓ | ✓ |
| Section Navigation | ✓ | ✓ | Horizontal Swipe |

---

# Navigation Accessibility Checklist

✓ Semantic `<nav>`

✓ Visible focus indicators

✓ Keyboard navigation

✓ Escape closes mobile menu

✓ Focus trapped inside mobile menu

✓ `aria-current="page"` for active page

✓ Breadcrumbs announced correctly

✓ Minimum 44×44px touch targets

✓ Navigation usable without JavaScript (where practical)

---

# UX Principles

Navigation should never require visitors to guess.

Every navigation element should:

- Clearly communicate where it leads.
- Respond immediately to interaction.
- Maintain consistent behavior across devices.
- Avoid unnecessary complexity.
- Support both first-time and returning visitors.

The goal is to make exploration feel effortless while keeping the visitor oriented at all times.

---

# Developer Notes

Navigation components should be implemented as reusable modules shared across all pages.

The sticky navigation, mobile menu, scroll indicator, and section navigation should rely on reusable JavaScript utilities rather than page-specific code. This approach simplifies maintenance and supports future expansion, including authentication menus, multi-branch navigation, and dashboard navigation without redesigning the interaction patterns.

---

# Part 2 Completion Summary

## Completed Topics

- Navigation Overview
- Desktop Navigation
- Mobile Navigation
- Sticky Navigation
- Announcement Bar
- Breadcrumb Navigation
- Scroll Indicator
- Section Navigation
- Responsive Navigation Matrix
- Accessibility Checklist
- Developer Notes

These standards establish the complete navigation interaction system for Ember & Oak Coffee Co. and serve as the foundation for all navigation-related frontend development.

---

**End of Part 2**

# 05_INTERACTION_GUIDELINES.md

# Ember & Oak Coffee Co.
## Interaction Guidelines
### Part 3 — Button Interactions

---

# Button System Overview

## Purpose

Buttons are the primary interaction components throughout the Ember & Oak Coffee Co. website.

Every important action a visitor performs begins with a button.

Because of this, buttons must always communicate:

- Importance
- Clickability
- System Status
- Confidence

Buttons should feel tactile, responsive, and consistent regardless of where they appear.

---

# Button Design Principles

Every button should:

✓ Clearly communicate its purpose

✓ Respond immediately to interaction

✓ Remain accessible

✓ Be easy to recognize

✓ Never surprise the visitor

✓ Provide visual feedback

---

# Button Hierarchy

Priority determines appearance.

```
Primary

↓

Secondary

↓

Ghost

↓

Icon

↓

Text Link
```

Only one Primary Button should dominate a section.

---

# PRIMARY BUTTON

---

## Purpose

Represents the most important action on the page.

Examples

- Explore Menu
- Visit Us
- Read Article
- Submit
- Subscribe
- Order Ahead (Future)

---

## Visual Style

Background

Primary Brand Color

Text

White

Shadow

Medium

Border Radius

Large

---

## Mouse Interaction

Hover

↓

Background slightly lighter

↓

Shadow increases

↓

Cursor becomes pointer

---

## Click

↓

Button depresses

↓

Action executes

---

## Keyboard

Tab

↓

Focus Ring

↓

Enter

↓

Click

---

## Touch

Tap

↓

Pressed Animation

↓

Action

---

## Animation

Hover

200ms

Press

100ms

Release

150ms

---

## Accessibility

Minimum size

44×44px

Visible focus

Required

---

## Future Backend

Triggers

- Forms
- Authentication
- Orders
- Reservations
- Payments

---

# SECONDARY BUTTON

---

## Purpose

Represents an alternative action.

Examples

- Learn More
- Read Our Story
- View Journal
- Cancel
- Back

---

## Visual Style

Outline Button

Transparent Background

Brand Border

---

## Hover

↓

Background fills lightly

↓

Border darkens

---

## Click

↓

Press

↓

Action

---

## Accessibility

Same touch targets as Primary Button.

---

## Future Backend

Navigation

Secondary actions

---

# GHOST BUTTON

---

## Purpose

Provide low-emphasis actions.

---

## Examples

Skip

Close

View More

Dismiss

---

## Style

Transparent

No Border

Minimal Shadow

---

## Hover

↓

Background tint

↓

Text darkens

---

## Click

↓

Immediate response

---

## Usage

Never use for critical actions.

---

# ICON BUTTON

---

## Purpose

Represent compact actions.

---

## Examples

Instagram

Facebook

Search

Menu

Close

Share

Favorite (Future)

---

## Layout

Icon only

or

Icon + Label

---

## Hover

↓

Background tint

↓

Scale 1.05

---

## Press

↓

Scale 0.96

---

## Accessibility

Requires accessible label.

Example

```
aria-label="Open Navigation Menu"
```

---

# TEXT LINK

---

## Purpose

Inline navigation.

---

## Examples

Read More

View All

See Full Menu

Learn More

---

## Hover

↓

Underline animation

↓

Text color transition

---

## Click

↓

Navigate

---

## Accessibility

Clearly distinguish from normal text.

Never rely only on color.

---

# BUTTON STATES

Every button supports the following states.

---

# DEFAULT

Normal appearance.

Ready for interaction.

---

# HOVER

Purpose

Confirm clickability.

---

## Behavior

Background

Slightly lighter

Shadow

Slightly larger

Cursor

Pointer

---

## Timing

200ms

---

# FOCUS

Purpose

Support keyboard users.

---

## Trigger

Tab

---

## Appearance

High contrast outline.

Never removed.

---

## Accessibility

Required for WCAG compliance.

---

# PRESSED

Purpose

Confirm interaction.

---

## Behavior

Button moves down 2px.

Shadow reduced.

Scale

98%

---

## Timing

100ms

---

# DISABLED

Purpose

Prevent unavailable actions.

---

## Appearance

Reduced opacity

No hover

No pointer cursor

---

## Examples

Empty Form

↓

Submit Disabled

---

Future

Unavailable Reservation

↓

Reserve Disabled

---

## Accessibility

Explain why action is disabled whenever possible.

---

# LOADING

Purpose

Show that the system is processing.

---

## Examples

Submitting Form

Loading Articles

Checking Availability

Processing Payment

---

## Appearance

Spinner

↓

Text changes

↓

Button disabled

---

Example

```
Submit

↓

Submitting...

↓

Spinner
```

---

## JavaScript

Disable duplicate clicks.

---

## Future Backend

API calls

Authentication

Orders

Reservations

---

# SUCCESS

Purpose

Confirm completed action.

---

## Examples

Newsletter

↓

Subscribed!

---

Contact Form

↓

Message Sent

---

Reservation

↓

Confirmed

---

## Appearance

Green confirmation icon

Temporary success text

---

## Duration

2–3 seconds

---

# ERROR

Purpose

Clearly communicate failure.

---

## Examples

Network Error

↓

Retry

---

Validation Error

↓

Correct Fields

---

Payment Failed

↓

Try Again

---

## Appearance

Red border

Error icon

Clear message

---

## Recovery

Always provide:

Retry

or

Correct Input

---

# BUTTON TRANSITIONS

| State | Duration |
|---------|-----------|
| Hover | 200ms |
| Focus | 150ms |
| Press | 100ms |
| Release | 150ms |
| Loading | Immediate |
| Success | 250ms |
| Error | 250ms |

---

# Responsive Behavior

## Desktop

Mouse hover enabled.

---

## Tablet

Hover optional.

Touch optimized.

---

## Mobile

No hover.

Tap feedback only.

Buttons become full width when appropriate.

---

# JavaScript Responsibilities

Current

- Hover effects
- Press animation
- Loading state
- Disabled state

Future

- Analytics
- Debounce rapid clicks
- Double-submit prevention
- API status handling
- Optimistic UI updates

---

# Accessibility Checklist

✓ Minimum touch target (44×44px)

✓ Visible keyboard focus

✓ Accessible labels

✓ Icon buttons include `aria-label`

✓ Disabled buttons remain readable

✓ Loading states announced

✓ Success messages announced

✓ Error messages announced

✓ Color is never the only indicator

---

# UX Guidelines

Buttons should answer three questions immediately:

1. **Can I click this?**

2. **What will happen if I click it?**

3. **Did my action succeed?**

Visitors should never wonder whether the system received their input.

Every button interaction should provide immediate visual feedback and a clear outcome.

---

# Future Backend Examples

## Newsletter

```
Email

↓

Subscribe

↓

Loading

↓

Success Toast
```

---

## Reservation

```
Reserve

↓

Availability Check

↓

Loading

↓

Confirmed
```

---

## Order Ahead

```
Checkout

↓

Payment

↓

Loading

↓

Order Confirmed
```

---

## Loyalty

```
Redeem Reward

↓

Processing

↓

Reward Activated
```

---

# Button State Matrix

| State | Hover | Click | Keyboard | Touch | Backend |
|--------|:-----:|:-----:|:--------:|:-----:|:-------:|
| Default | ✓ | ✓ | ✓ | ✓ | ✓ |
| Hover | ✓ | — | — | — | — |
| Focus | — | ✓ | ✓ | — | — |
| Pressed | ✓ | ✓ | ✓ | ✓ | ✓ |
| Disabled | ✗ | ✗ | ✗ | ✗ | ✓ |
| Loading | ✗ | ✗ | ✗ | ✗ | ✓ |
| Success | — | — | — | — | ✓ |
| Error | — | Retry | Retry | Retry | ✓ |

---

# Developer Notes

Buttons are the highest-priority interactive elements in the Ember & Oak design system.

All button variants should be implemented as reusable CSS classes with shared JavaScript behaviors rather than page-specific implementations.

Future backend features—including authentication, online ordering, reservations, loyalty rewards, and payments—should reuse these interaction patterns to ensure consistency across the entire application.

---

# Part 3 Completion Summary

## Completed Topics

- Button System Overview
- Button Hierarchy
- Primary Button
- Secondary Button
- Ghost Button
- Icon Button
- Text Link
- Button States
  - Default
  - Hover
  - Focus
  - Pressed
  - Disabled
  - Loading
  - Success
  - Error
- Responsive Behavior
- JavaScript Responsibilities
- Accessibility Checklist
- Future Backend Examples
- Button State Matrix

These guidelines establish a complete interaction standard for every button used throughout the Ember & Oak Coffee Co. website.

---

**End of Part 3**

# 05_INTERACTION_GUIDELINES.md

# Ember & Oak Coffee Co.
## Interaction Guidelines
### Part 4 — Card Interactions

---

# Card System Overview

## Purpose

Cards are the primary content containers throughout the Ember & Oak Coffee Co. website.

Unlike buttons, which initiate actions, cards are designed to present information while encouraging exploration.

Cards should feel:

- Interactive
- Organized
- Premium
- Easy to scan
- Consistent

Every card should communicate its purpose within seconds.

---

# Card Design Principles

Every card should:

✓ Feel clickable when interactive

✓ Maintain consistent spacing

✓ Animate subtly

✓ Never distract from content

✓ Be fully responsive

✓ Support keyboard navigation

✓ Provide touch feedback on mobile

---

# Card Hierarchy

Cards are grouped according to importance.

```
Featured Cards

↓

Content Cards

↓

Supporting Cards

↓

Informational Cards
```

---

# DRINK CARDS

---

## Purpose

Display beverages available on the Menu page.

---

## Typical Content

- Drink Image
- Drink Name
- Description
- Price
- Badge
- CTA (Future)

---

## Layout

```
Image

Drink Name

Description

Price

Badge
```

---

## Hover Behavior

Mouse Hover

↓

Card lifts 6px

↓

Shadow increases

↓

Drink image zooms slightly

↓

Cursor becomes pointer

---

## Click Behavior

Current

↓

No action

Future

↓

Quick View Modal

---

## Mobile

Tap

↓

Pressed animation

↓

Open drink details (Future)

---

## Future Backend

- Favorites
- Add to Cart
- Nutritional Information

---

# COFFEE ORIGIN CARDS

---

## Purpose

Showcase Philippine coffee-growing regions.

---

## Content

- Province
- Bean Variety
- Roast Level
- Flavor Notes
- Origin Image

---

## Hover

↓

Card elevation

↓

Map icon highlights

↓

Image zoom

---

## Click

Future

↓

Coffee Details Modal

↓

Farmer Story

---

## Mobile

Tap

↓

Expand Details

---

## Backend

coffee_origins

---

# REVIEW CARDS

---

## Purpose

Display customer testimonials.

---

## Content

- Customer Name
- Rating
- Review
- Date

---

## Hover

↓

Subtle elevation

↓

Quotation icon animation

---

## Click

No action

---

## Future

↓

Google Review

↓

Customer Profile

---

## Backend

customer_reviews

---

# GALLERY CARDS

---

## Purpose

Display café photography.

---

## Content

- Image
- Caption (optional)

---

## Hover

↓

Image zoom

↓

Overlay appears

↓

View Icon fades in

---

## Click

↓

Open Lightbox

---

## Mobile

Tap

↓

Fullscreen Image

---

## Future

Gallery Navigation

Image Sharing

---

## Backend

gallery_images

---

# ARTICLE CARDS

---

## Purpose

Display Journal articles.

---

## Content

- Cover Image
- Category
- Title
- Excerpt
- Reading Time
- Publish Date

---

## Hover

↓

Image zoom

↓

Title color changes

↓

Shadow increases

---

## Click

↓

Open Article

---

## Future

Save Article

Like

Share

---

## Backend

journal_articles

---

# FEATURE CARDS

---

## Purpose

Highlight café benefits.

---

## Examples

- Free Wi-Fi
- Local Coffee
- Fresh Pastries
- Cozy Workspace

---

## Hover

↓

Icon animates

↓

Background lightens

↓

Card lifts

---

## Click

Usually non-clickable

Future

↓

Learn More

---

# EVENT CARDS

---

## Purpose

Promote upcoming community events.

---

## Content

- Image
- Event Name
- Date
- Time
- Description

---

## Hover

↓

Poster zoom

↓

Date highlights

↓

Shadow increases

---

## Click

↓

Open Event

---

## Future

Register

Add to Calendar

Waitlist

---

## Backend

events

---

# LOCATION CARDS

---

## Purpose

Present store information.

---

## Content

- Address
- Hours
- Contact
- Map Preview

---

## Hover

↓

Border highlight

↓

Map preview brightens

---

## Click

↓

Open Google Maps

---

## Mobile

Tap

↓

Maps App

---

## Backend

store_locations

---

# Hover Behavior

---

## Purpose

Communicate interactivity before clicking.

---

## Standard Hover Rules

Interactive cards:

✓ Lift slightly

✓ Increase shadow

✓ Image zoom

✓ Cursor pointer

Non-interactive cards:

✓ Minimal shadow change only

No pointer cursor

---

## Timing

Hover In

200ms

Hover Out

200ms

---

# Click Behavior

---

## Purpose

Clearly communicate that an action occurred.

---

## Standard Click Animation

Mouse Down

↓

Card compresses

98%

↓

Mouse Up

↓

Return to normal

↓

Navigate

or

Open Modal

---

## Navigation Cards

↓

Navigate immediately

---

## Informational Cards

↓

Open details

---

# Touch Behavior

---

## Purpose

Provide feedback for touchscreen devices.

---

## Tap

↓

Card darkens slightly

↓

Scale 98%

↓

Action executes

---

## Long Press

Avoid

Unless future context menus are introduced.

---

## Swipe

Supported only for:

Gallery

Carousels

Future dashboards

---

# Loading Cards

---

## Purpose

Display placeholders while content loads.

---

## Example

```
██████████

██████

██████████████
```

---

## Animation

Skeleton shimmer

---

## Duration

Until data loads

---

## Backend

Dynamic content

---

# Empty Card States

---

## Gallery

"No photos available yet."

---

## Reviews

"Be the first to share your experience."

---

## Events

"No upcoming events."

---

## Journal

"No articles found."

---

## Recovery

Provide CTA

Browse

Return Home

Subscribe

---

# Card Animation Standards

| Interaction | Duration |
|-------------|----------|
| Hover Lift | 200ms |
| Image Zoom | 250ms |
| Shadow Transition | 200ms |
| Press Animation | 100ms |
| Fade | 250ms |
| Skeleton | Infinite |

---

# Responsive Behavior

## Desktop

Hover

Click

Keyboard

---

## Tablet

Hover (where supported)

Touch

---

## Mobile

Tap only

No hover dependency

Cards become full width

---

# Accessibility Checklist

✓ Entire card keyboard accessible (if clickable)

✓ Visible focus ring

✓ Images include alt text

✓ Card titles use proper heading hierarchy

✓ Icons include accessible labels where needed

✓ Cards never rely solely on color

✓ Minimum touch target maintained

✓ Reduced-motion respected

---

# JavaScript Responsibilities

## Current

- Hover effects
- Card animations
- Scroll reveal
- Gallery interactions

---

## Future

- Quick View Modals
- Save Favorites
- Add to Cart
- Gallery Lightbox
- Event Registration
- Article Bookmarking
- Dynamic Card Loading
- Infinite Scroll
- Recommendation Engine

---

# Future Backend Examples

## Drink Card

```
Drink Card

↓

Quick View

↓

Add to Cart

↓

Checkout
```

---

## Event Card

```
Event Card

↓

Register

↓

Confirmation
```

---

## Article Card

```
Article Card

↓

Read

↓

Bookmark

↓

Reading History
```

---

## Location Card

```
Location Card

↓

Directions

↓

Maps
```

---

# UX Principles

Cards should invite exploration without overwhelming visitors.

Every interactive card should answer three questions immediately:

1. **What is this?**

2. **Can I interact with it?**

3. **What happens if I do?**

The interaction should feel smooth, predictable, and visually consistent across every page.

---

# Developer Notes

All cards should be implemented as reusable HTML components styled with shared CSS classes and enhanced by reusable JavaScript modules.

Each card type should inherit from a common interaction pattern (hover, focus, pressed, loading) while allowing specialized behaviors such as opening a modal, navigating to another page, or triggering future backend actions.

This approach ensures consistency across the portfolio site today while keeping the frontend architecture ready for future Supabase-powered features.

---

# Part 4 Completion Summary

## Completed Topics

- Card System Overview
- Drink Cards
- Coffee Origin Cards
- Review Cards
- Gallery Cards
- Article Cards
- Feature Cards
- Event Cards
- Location Cards
- Hover Behavior
- Click Behavior
- Touch Behavior
- Loading Cards
- Empty Card States
- Animation Standards
- Responsive Behavior
- Accessibility Checklist
- JavaScript Responsibilities
- Future Backend Examples

These guidelines establish a unified interaction standard for every card component used throughout the Ember & Oak Coffee Co. website.

---

**End of Part 4**

# 05_INTERACTION_GUIDELINES.md

# Ember & Oak Coffee Co.
## Interaction Guidelines
### Part 5 — Form Interactions

---

# Forms Overview

## Purpose

Forms are the primary method of communication between visitors and Ember & Oak Coffee Co.

Whether subscribing to the newsletter, sending an inquiry, making a future reservation, or joining the loyalty program, every form should feel simple, trustworthy, and effortless.

Forms should minimize friction while maximizing completion rates.

---

# Form Design Principles

Every form should:

✓ Be easy to understand

✓ Ask only for necessary information

✓ Provide immediate feedback

✓ Prevent mistakes whenever possible

✓ Preserve user input

✓ Be fully accessible

✓ Work consistently across all devices

---

# Form Interaction Hierarchy

```
Input

↓

Validation

↓

Feedback

↓

Submission

↓

Confirmation
```

Every form follows this interaction pattern.

---

# INPUT FIELDS

---

## Purpose

Collect user information clearly and consistently.

---

## Supported Inputs

- Text
- Email
- Phone
- Password (Future)
- Number
- Date (Future)
- Search
- URL (Future)

---

## Default State

Clean border

Placeholder visible

Cursor ready

---

## Hover

↓

Border darkens slightly

↓

Cursor becomes text caret

---

## Focus

↓

Brand-colored border

↓

Soft glow

↓

Placeholder fades slightly

---

## Filled

↓

Placeholder disappears

↓

Value remains visible

---

## Accessibility

- Associated `<label>`
- Keyboard accessible
- Minimum height: **44px**
- Clear focus indicator

---

# LABELS

---

## Purpose

Clearly identify every form field.

---

## Guidelines

Labels should:

- Always remain visible
- Be positioned above the input
- Use sentence case
- Be concise and descriptive

---

### Good Examples

Full Name

Email Address

Phone Number

Message

---

### Avoid

Name

Input Here

Field 1

---

## Required Fields

Indicate with:

```
Email Address *
```

---

## Accessibility

Every input must be associated with a visible `<label>`.

Never rely solely on placeholders.

---

# PLACEHOLDERS

---

## Purpose

Provide examples—not instructions.

---

## Examples

Email

```
name@example.com
```

---

Phone

```
0917 123 4567
```

---

Message

```
Tell us how we can help...
```

---

## Rules

✓ Keep placeholders short

✓ Use realistic examples

✗ Never replace labels

---

# VALIDATION

---

## Purpose

Help visitors correct mistakes before submission.

---

## Validation Types

- Required Fields
- Email Format
- Character Limits
- Number Format
- Future Backend Validation

---

## Real-Time Validation

```
User Types

↓

Validation Runs

↓

Feedback Updates
```

---

## Success

Green border

Check icon

Optional success text

---

## Error

Red border

Error icon

Helpful message

---

## Example

```
Email Address

✗ Please enter a valid email address.
```

---

## Accessibility

Errors announced by screen readers.

Focus moves to first invalid field after submission.

---

# DROPDOWN MENUS

---

## Purpose

Allow visitors to choose from predefined options.

---

## Example

Inquiry Type

▼

- General Question
- Feedback
- Catering
- Events
- Partnership

---

## Interaction

Click

↓

Expand List

↓

Select Item

↓

Collapse

---

## Keyboard

Arrow Keys

↓

Navigate Options

Enter

↓

Select

Escape

↓

Close

---

## Accessibility

Native `<select>` preferred unless custom behavior is required.

---

# TEXTAREA

---

## Purpose

Collect longer messages.

---

## Examples

Contact Form

Future Catering Inquiry

Future Reservation Notes

---

## Interaction

Focus

↓

Border highlights

↓

User types

↓

Character counter (future)

---

## Resize

Vertical resize only.

---

## Accessibility

Associated label required.

---

# CHECKBOXES

---

## Purpose

Allow multiple selections.

---

## Examples

Newsletter Consent

Accept Terms (Future)

Receive Promotions

---

## Interaction

Click

↓

Checkmark appears

↓

Value selected

---

## Keyboard

Space

↓

Toggle selection

---

## Accessibility

Entire label clickable.

---

# RADIO BUTTONS

---

## Purpose

Allow only one selection.

---

## Examples

Preferred Contact Method

○ Email

○ Phone

---

Milk Selection (Future)

○ Whole

○ Oat

○ Almond

---

## Interaction

Select

↓

Previous option deselected

---

## Accessibility

Grouped using `<fieldset>` and `<legend>`.

---

# NEWSLETTER FORM

---

## Purpose

Collect email subscriptions.

---

## Fields

- Email Address

---

## User Journey

```
Enter Email

↓

Validate

↓

Submit

↓

Loading

↓

Success Toast
```

---

## Success Message

"You're subscribed! See you in your inbox."

---

## Future Backend

newsletter_subscribers

---

# CONTACT FORM

---

## Purpose

Allow visitors to contact the café.

---

## Fields

- Full Name
- Email Address
- Phone (Optional)
- Inquiry Type
- Message

---

## User Journey

```
Complete Form

↓

Validate

↓

Submit

↓

Loading

↓

Success
```

---

## Success Message

"Thank you! We'll get back to you as soon as possible."

---

## Future Backend

contact_inquiries

---

# SUCCESS STATE

---

## Purpose

Reassure visitors that their submission was successful.

---

## Visual Feedback

✓ Green success icon

✓ Confirmation message

✓ Optional toast notification

---

## Examples

Newsletter

```
Subscribed Successfully
```

---

Contact Form

```
Message Sent Successfully
```

---

Reservation (Future)

```
Reservation Confirmed
```

---

## Timing

Visible for approximately **2–3 seconds**.

---

# ERROR STATE

---

## Purpose

Clearly explain what needs to be corrected.

---

## Appearance

- Red border
- Error icon
- Plain-language message

---

## Examples

Required Field

```
Please enter your name.
```

---

Invalid Email

```
Please enter a valid email address.
```

---

Network Error

```
Something went wrong. Please try again.
```

---

## Recovery

Always provide a clear next step.

---

# LOADING STATE

---

## Purpose

Prevent duplicate submissions while the system processes the request.

---

## Appearance

Button disabled

↓

Spinner appears

↓

Button text updates

---

## Example

```
Send Message

↓

Sending...

⟳
```

---

## Behavior

- Disable all submit actions
- Preserve entered data
- Ignore duplicate clicks

---

## Future Backend

- API Requests
- Email Sending
- Reservations
- Orders
- Authentication

---

# Form Animation Standards

| Interaction | Duration |
|-------------|----------|
| Focus | 150ms |
| Border Transition | 150ms |
| Validation | Immediate |
| Error Message | 200ms |
| Success Message | 250ms |
| Loading Spinner | Immediate |
| Toast Notification | 300ms |

---

# Responsive Behavior

## Desktop

- Full-width labels
- Comfortable spacing
- Mouse and keyboard optimized

---

## Tablet

- Larger touch targets
- Simplified spacing

---

## Mobile

- Full-width inputs
- Large tap targets
- Native mobile keyboards
- Email keyboard for email fields
- Numeric keypad where appropriate

---

# Accessibility Checklist

✓ Every field has a visible label

✓ Required fields clearly identified

✓ Keyboard accessible

✓ Focus indicators always visible

✓ Screen readers announce validation errors

✓ Error messages linked to inputs

✓ Color is not the only indicator

✓ Minimum touch target of 44×44px

✓ Logical tab order

✓ Autocomplete attributes where appropriate

---

# JavaScript Responsibilities

## Current

- Input validation
- Form submission
- Error messages
- Success messages
- Toast notifications
- Loading state handling

---

## Future

- Auto-save drafts
- Spam protection
- API integration
- File uploads
- Dynamic validation
- Multi-step forms
- Reservation calendar
- Authentication forms

---

# Future Backend Examples

## Newsletter

```
Email

↓

Validate

↓

Supabase

↓

Confirmation Email
```

---

## Contact Form

```
Submit

↓

Validation

↓

Database

↓

Notification Email

↓

Success
```

---

## Reservation

```
Complete Form

↓

Availability Check

↓

Confirmation
```

---

## Loyalty Signup

```
Register

↓

Verification

↓

Dashboard
```

---

# UX Principles

A good form should never make visitors wonder:

- What information is required?
- Why can't I continue?
- Did my submission work?

Every form should provide clear guidance, immediate feedback, and a reassuring confirmation when complete.

The goal is to make completing a form feel as effortless as ordering a cup of coffee.

---

# Developer Notes

All forms should be built from reusable input components with shared validation logic and consistent visual states.

Validation should occur on both the client side (for immediate feedback) and the server side (once backend functionality is introduced). The frontend should gracefully handle loading, success, and error states without clearing user-entered data unless submission is successful.

---

# Part 5 Completion Summary

## Completed Topics

- Forms Overview
- Input Fields
- Labels
- Placeholders
- Validation
- Dropdown Menus
- Textareas
- Checkboxes
- Radio Buttons
- Newsletter Form
- Contact Form
- Success State
- Error State
- Loading State
- Responsive Behavior
- Accessibility Checklist
- JavaScript Responsibilities
- Future Backend Examples

These guidelines define the complete interaction standard for all forms across the Ember & Oak Coffee Co. website and establish a scalable foundation for future backend-powered features.

---

**End of Part 5**

# 05_INTERACTION_GUIDELINES.md

# Ember & Oak Coffee Co.
## Interaction Guidelines
### Part 6 — Motion & Animation Guidelines

---

# Motion System Overview

## Purpose

Motion is one of the most powerful tools for communicating interaction.

Animations should never exist purely for decoration—they should guide attention, communicate state changes, reinforce hierarchy, and make the interface feel responsive.

At Ember & Oak, animations should feel:

- Warm
- Natural
- Calm
- Elegant
- Lightweight

The goal is to create a premium café experience without distracting from the content.

---

# Motion Design Philosophy

Motion should:

✓ Guide users

✓ Reinforce interactions

✓ Improve usability

✓ Reduce cognitive load

✓ Feel natural

Motion should never:

✗ Delay user actions

✗ Distract from content

✗ Feel excessive

✗ Cause motion sickness

---

# Motion Principles

Every animation should satisfy at least one of these purposes:

- Indicate interaction
- Reveal information
- Confirm an action
- Improve orientation
- Communicate system status

If an animation serves none of these purposes, it should not exist.

---

# Animation Hierarchy

```
Major Motion

↓

Section Motion

↓

Component Motion

↓

Micro-interactions
```

---

# PAGE TRANSITIONS

---

## Purpose

Create smooth movement between pages.

---

## Current Behavior

Traditional multi-page navigation.

Each page loads independently.

---

## Transition

```
Current Page

↓

Fade Out

↓

New Page

↓

Fade In
```

---

## Duration

250ms

---

## Scroll Behavior

After navigation:

```
Scroll Position

↓

Top of Page
```

---

## Future

Single Page Application transitions.

---

# SCROLL REVEAL

---

## Purpose

Gradually introduce content.

---

## Trigger

Element enters viewport.

---

## Behavior

```
Hidden

↓

Fade

↓

Slide Up

↓

Visible
```

---

## Animation

Opacity

0 → 100%

Translate Y

20px → 0

---

## Duration

300ms

---

## Delay

50–100ms between grouped elements.

---

## Sections

- Feature Cards
- Drink Cards
- Coffee Origins
- Reviews
- Gallery
- Articles

---

# FADE

---

## Purpose

Provide subtle visual transitions.

---

## Usage

- Hero Content
- Toasts
- Modals
- Images
- Navigation
- Loading States

---

## Animation

Opacity

0 → 100%

---

## Duration

200–250ms

---

## Avoid

Long fade durations.

---

# SCALE

---

## Purpose

Provide tactile interaction.

---

## Usage

Buttons

Cards

Icons

Images

---

## Hover

```
100%

↓

102%
```

---

## Press

```
100%

↓

98%
```

---

## Duration

150ms

---

## Accessibility

Scaling should remain subtle.

---

# SLIDE

---

## Purpose

Reveal hidden content.

---

## Examples

Mobile Navigation

Accordion

Modals

Announcement Bar

---

## Directions

Top

Bottom

Left

Right

---

## Example

```
Hidden

↓

Slide Down

↓

Visible
```

---

## Duration

250–300ms

---

# IMAGE ZOOM

---

## Purpose

Encourage exploration.

---

## Applies To

- Hero Image
- Drink Cards
- Gallery
- Coffee Origin Cards
- Article Covers

---

## Hover

```
100%

↓

105%
```

---

## Mobile

No hover.

Static images.

---

## Duration

250ms

---

## Rules

Zoom only the image.

Never resize the entire card.

---

# PARALLAX

---

## Purpose

Add subtle depth to selected hero sections.

---

## Usage

Hero Background

Large Promotional Sections

---

## Behavior

Background moves slower than page content.

---

## Speed

20–30% slower than foreground.

---

## Restrictions

Use sparingly.

Maximum one parallax section per page.

Disable on low-performance devices if necessary.

---

## Future

CSS transform with Intersection Observer.

---

# HOVER ANIMATIONS

---

## Purpose

Communicate interactivity before clicking.

---

## Elements

Buttons

Cards

Navigation

Gallery

Icons

Links

---

## Hover Effects

Buttons

↓

Background transition

Cards

↓

Lift + Shadow

Links

↓

Underline animation

Icons

↓

Rotate or scale slightly

---

## Timing

150–200ms

---

# LOADING SKELETON

---

## Purpose

Provide perceived performance while data loads.

---

## Examples

Journal Articles

Menu Items

Gallery

Events

Future Dashboard

---

## Appearance

```
██████████

██████

████████████
```

---

## Animation

Soft shimmer.

---

## Duration

Until content loads.

---

## Future Backend

Supabase queries

API requests

---

# REDUCED MOTION

---

## Purpose

Respect visitors who prefer reduced animations.

---

## Trigger

```
prefers-reduced-motion
```

---

## Behavior

Disable

- Bounce
- Parallax
- Zoom
- Large slides

Reduce

- Fade duration
- Hover movement

Maintain

- Focus indicators
- Loading feedback
- Toast notifications

---

## Accessibility

Animations should never be required to understand the interface.

---

# Animation Timing Standards

| Animation | Duration |
|------------|----------|
| Hover | 150–200ms |
| Button Press | 100ms |
| Fade | 200–250ms |
| Scale | 150ms |
| Slide | 250–300ms |
| Scroll Reveal | 300ms |
| Image Zoom | 250ms |
| Parallax | Continuous |
| Skeleton | Continuous |
| Toast | 300ms |
| Modal | 250ms |

---

# Animation Easing

Standard easing should remain consistent across the project.

Recommended timing functions:

```
ease-out
```

For entrances

---

```
ease-in-out
```

For hover transitions

---

```
linear
```

For skeleton shimmer

---

Avoid using multiple easing curves within the same interaction.

---

# Performance Guidelines

Animations should:

✓ Use `transform`

✓ Use `opacity`

✓ Avoid animating width or height

✓ Avoid layout recalculations

✓ Use GPU acceleration where appropriate

---

Avoid animating:

- Width
- Height
- Top
- Left
- Margin

Prefer:

- Transform
- Opacity

---

# JavaScript Responsibilities

## Current

- Scroll Reveal
- Sticky Navigation
- Toast Animations
- Modal Animation
- Mobile Navigation
- Accordion

---

## Future

- Page Transition Manager
- Infinite Scroll
- Lazy Loading
- Skeleton Control
- Real-time Updates
- Notification Animation
- Dashboard Charts
- Live Order Tracking

---

# Responsive Motion Behavior

## Desktop

Full animation system enabled.

---

## Tablet

Reduced parallax intensity.

Touch-friendly transitions.

---

## Mobile

No hover animations.

Minimal motion.

Optimized for battery efficiency.

---

# Accessibility Checklist

✓ Supports `prefers-reduced-motion`

✓ Motion never required to understand content

✓ Animations remain under 300ms where practical

✓ Focus indicators never animated away

✓ No flashing content

✓ No auto-playing distracting animations

✓ Users remain in control of interactions

---

# UX Principles

Motion should feel like a helpful guide—not entertainment.

Visitors should notice that the interface feels polished without consciously noticing the animations themselves.

Every animation should answer one of these questions:

- What changed?
- What can I interact with?
- Where should I look next?
- Did my action succeed?

If the animation does not answer one of these questions, it should be removed.

---

# Future Backend Examples

## Reservation

```
Reserve

↓

Loading Skeleton

↓

Availability

↓

Confirmation Animation
```

---

## Online Ordering

```
Add to Cart

↓

Cart Badge Animation

↓

Checkout
```

---

## Loyalty

```
Points Earned

↓

Counter Animation

↓

Reward Progress
```

---

## Notifications

```
New Notification

↓

Toast

↓

Dismiss
```

---

# Motion Matrix

| Animation | Desktop | Tablet | Mobile | Future Backend |
|------------|:-------:|:------:|:------:|:--------------:|
| Page Transition | ✓ | ✓ | ✓ | ✓ |
| Scroll Reveal | ✓ | ✓ | ✓ | ✓ |
| Fade | ✓ | ✓ | ✓ | ✓ |
| Scale | ✓ | ✓ | ✓ | ✓ |
| Slide | ✓ | ✓ | ✓ | ✓ |
| Image Zoom | ✓ | Limited | ✗ | ✓ |
| Parallax | ✓ | Limited | ✗ | ✓ |
| Hover | ✓ | Limited | ✗ | ✓ |
| Loading Skeleton | ✓ | ✓ | ✓ | ✓ |
| Reduced Motion | ✓ | ✓ | ✓ | ✓ |

---

# Developer Notes

The Ember & Oak motion system should be implemented using reusable animation utilities rather than page-specific CSS.

Animation classes should be centralized and reusable across all components, ensuring consistent timing, easing, and behavior. JavaScript should only trigger state changes (such as adding or removing animation classes), while CSS handles the animation itself.

This separation keeps the codebase maintainable and allows future backend-powered interactions to inherit the same polished motion language.

---

# Part 6 Completion Summary

## Completed Topics

- Motion System Overview
- Motion Design Philosophy
- Animation Principles
- Page Transitions
- Scroll Reveal
- Fade
- Scale
- Slide
- Image Zoom
- Parallax
- Hover Animations
- Loading Skeleton
- Reduced Motion
- Timing Standards
- Easing Standards
- Performance Guidelines
- Responsive Motion Behavior
- Accessibility Checklist
- JavaScript Responsibilities
- Future Backend Examples
- Motion Matrix

These guidelines define the complete animation language for the Ember & Oak Coffee Co. website, ensuring every movement is intentional, accessible, performant, and consistent.

---

**End of Part 6**

# 05_INTERACTION_GUIDELINES.md

# Ember & Oak Coffee Co.
## Interaction Guidelines
### Part 7 — Feedback Components

---

# Feedback System Overview

## Purpose

Feedback components communicate what is happening after a visitor performs an action or when the website enters a particular state.

They answer questions such as:

- Did my action work?
- Is the website still processing?
- What went wrong?
- What should I do next?
- Is this feature available?
- Is there any content to display?

A well-designed feedback system reduces uncertainty and helps visitors feel confident while using the website.

Feedback must be immediate, clear, accessible, and visually consistent across all pages.

---

# Feedback Design Philosophy

Feedback should feel supportive rather than technical.

Messages should use plain, friendly language that matches Ember & Oak’s warm neighborhood personality.

The interface should never:

- Blame the visitor
- Display unexplained error codes
- Use vague messages such as “Invalid”
- Leave a loading state running indefinitely
- Remove user-entered information after an error
- Present a dead end without a recovery action

Every feedback state should explain:

1. What happened
2. What it means
3. What the visitor can do next

---

# Feedback Categories

The website uses four primary feedback categories:

```text
Success

↓

Information

↓

Warning

↓

Error
```

Supporting states include:

- Empty States
- Loading States
- Skeleton Screens
- Confirmation Dialogs
- Coming Soon Modals

---

# Feedback Hierarchy

Different feedback types require different levels of visual attention.

## Level 1 — Critical Feedback

Used when immediate action or awareness is required.

Examples:

- Form submission failed
- Reservation could not be completed
- Payment failed
- Required information is missing
- Destructive action needs confirmation

Recommended components:

- Inline error message
- Error banner
- Confirmation dialog
- Persistent toast

---

## Level 2 — Important Feedback

Used when the visitor should be informed but may continue using the page.

Examples:

- Menu item is unavailable
- Seasonal promotion is ending
- Reservation slot has changed
- Some information could not be loaded

Recommended components:

- Warning message
- Informational banner
- Toast notification
- Inline status message

---

## Level 3 — Routine Feedback

Used to confirm normal actions.

Examples:

- Newsletter subscription completed
- Contact message submitted
- Filter cleared
- Link copied
- Preference saved

Recommended components:

- Success toast
- Inline success state
- Temporary confirmation message

---

## Level 4 — Passive Feedback

Used to communicate system progress or content availability.

Examples:

- Content is loading
- No articles match a search
- No seasonal specials are active
- Online ordering is not available yet

Recommended components:

- Skeleton screen
- Loading indicator
- Empty state
- Coming Soon modal

---

# Feedback Message Standards

All messages should follow these writing rules.

## Use Plain Language

Good:

> We couldn’t send your message. Please check your connection and try again.

Avoid:

> Error 503: Request processing failure.

---

## Be Specific

Good:

> Please enter a valid email address.

Avoid:

> Invalid input.

---

## Suggest a Recovery Action

Good:

> No drinks matched your search. Clear the filters or browse our best sellers.

Avoid:

> No results.

---

## Keep Messages Concise

Messages should usually contain:

- A short title
- One supporting sentence
- One recovery action when necessary

---

## Match the Brand Voice

Messages should feel:

- Warm
- Calm
- Helpful
- Respectful
- Reassuring

Avoid humor when the visitor may be worried about a payment, reservation, or lost information.

---

# TOAST NOTIFICATIONS

---

## Purpose

Toast notifications provide brief feedback without interrupting the visitor’s current task.

They are suitable for actions that do not require a full-page response or modal.

---

## Appropriate Uses

Use toasts for:

- Newsletter subscription confirmation
- Contact form submission confirmation
- Link copied
- Filters cleared
- Preference saved
- Item added to favorites in the future
- Reward redeemed in the future
- Temporary network warning
- Non-critical errors

Do not use toasts for:

- Complex instructions
- Long error explanations
- Critical payment errors requiring action
- Legal consent
- Important information that must remain visible
- Form-field validation

---

## Toast Anatomy

Each toast may contain:

1. Status icon
2. Title
3. Supporting message
4. Optional action
5. Dismiss button

Example:

```html
<div
  class="toast toast--success"
  role="status"
  aria-live="polite"
  aria-atomic="true"
>
  <span class="toast__icon" aria-hidden="true">
    <!-- success icon -->
  </span>

  <div class="toast__content">
    <p class="toast__title">You’re subscribed!</p>
    <p class="toast__message">
      Seasonal drinks and café updates are headed to your inbox.
    </p>
  </div>

  <button
    class="toast__close"
    type="button"
    aria-label="Dismiss notification"
  >
    <!-- close icon -->
  </button>
</div>
```

---

## Toast Types

### Success Toast

Used after a completed action.

Examples:

- Message sent
- Subscription completed
- Link copied
- Preferences saved

---

### Information Toast

Used for neutral updates.

Examples:

- Online ordering is coming soon
- Seasonal items are available for a limited time
- The menu was updated

---

### Warning Toast

Used when attention may be needed.

Examples:

- Your connection appears unstable
- Some menu items may be unavailable today
- Your reservation session will expire soon

---

### Error Toast

Used for non-critical failures.

Examples:

- We couldn’t load the latest articles
- Your message was not sent
- The request took too long

Error toasts should remain visible longer than success toasts.

---

## Desktop Placement

Recommended position:

```text
Lower Right Corner
```

Spacing:

- At least 24px from the viewport edge
- Above fixed controls or safe areas
- Maximum width of approximately 400px

Multiple toasts should stack vertically.

Newest toast appears closest to the viewport edge.

---

## Mobile Placement

Recommended position:

```text
Bottom of Screen
```

Behavior:

- Nearly full-width
- Respect device safe areas
- Avoid covering navigation buttons
- Allow manual dismissal
- Never block critical form controls

---

## Toast Duration

| Type | Suggested Duration |
|---|---:|
| Success | 4–5 seconds |
| Information | 5–6 seconds |
| Warning | 7–8 seconds |
| Error | 8–10 seconds or manual dismissal |

Pause auto-dismissal while:

- Hovered
- Keyboard-focused
- Screen reader interaction is active where practical

---

## Toast Animation

Entrance:

```text
Fade In

+

Slide Up
```

Exit:

```text
Fade Out

+

Slide Down
```

Recommended duration:

- Enter: 250–300ms
- Exit: 180–220ms

Reduced-motion mode should use a simple fade.

---

## Toast Accessibility

- Use `role="status"` for success and informational feedback.
- Use `role="alert"` only for urgent errors.
- Use `aria-live="polite"` for routine notifications.
- Use `aria-live="assertive"` sparingly.
- Ensure dismiss buttons have accessible labels.
- Do not move keyboard focus to routine toasts.
- Toast messages must not disappear before assistive technology can announce them.

---

## Toast JavaScript Responsibilities

JavaScript should:

- Create the toast
- Assign the correct status type
- Manage dismissal timing
- Pause dismissal during interaction
- Remove the toast from the DOM after closing
- Prevent duplicate messages when appropriate
- Maintain an accessible live region

Suggested functions:

```javascript
showToast()
dismissToast()
pauseToastTimer()
resumeToastTimer()
clearToasts()
```

---

# SUCCESS MESSAGES

---

## Purpose

Success messages confirm that a requested action has been completed.

They should reassure the visitor and explain what happens next.

---

## Common Success Scenarios

- Contact form submitted
- Newsletter subscription completed
- Future reservation confirmed
- Future order placed
- Future reward redeemed
- Event registration completed
- Profile information saved

---

## Success Message Structure

### Title

Clearly state the outcome.

Example:

> Message sent!

### Supporting Text

Explain the next step.

Example:

> Thanks for reaching out. Our team will respond as soon as possible.

### Optional Action

Examples:

- Return Home
- View Menu
- Add to Calendar
- Track Order
- Continue Browsing

---

## Inline Success State

Use an inline success panel when the result directly replaces a form.

Example:

```html
<section
  class="form-success"
  role="status"
  aria-labelledby="contact-success-title"
>
  <span class="form-success__icon" aria-hidden="true">
    <!-- check icon -->
  </span>

  <h2 id="contact-success-title">
    Your message is on its way.
  </h2>

  <p>
    Thank you for contacting Ember & Oak. We’ll get back to you soon.
  </p>
</section>
```

---

## Success Visual Style

Recommended visual signals:

- Check icon
- Soft green accent
- Warm neutral background
- Clear heading
- Comfortable spacing

Green should support the message but should not be the only success indicator.

---

## Success Animation

Suggested behavior:

```text
Loading Completes

↓

Success Icon Appears

↓

Message Fades In
```

Keep animation subtle.

Do not use large celebrations for routine tasks.

Future loyalty achievements may use slightly more expressive animation.

---

## Success Persistence

A success message should remain visible long enough for the visitor to understand the result.

For form replacement states, keep the message visible until the visitor navigates away or begins another action.

For toasts, use the standard timing rules.

---

# ERROR MESSAGES

---

## Purpose

Error messages explain why an action could not be completed and guide the visitor toward recovery.

---

## Error Categories

### Field-Level Error

Connected to a specific form field.

Example:

> Please enter a valid email address.

---

### Form-Level Error

Applies to the complete form.

Example:

> We couldn’t send your message. Review the highlighted fields and try again.

---

### Section-Level Error

Applies to a content area.

Example:

> We couldn’t load the latest articles.

---

### Page-Level Error

Applies to a major failure.

Example:

> Something went wrong while loading this page.

---

### Backend Error

Future errors produced by services such as Supabase, payment gateways, or ordering systems.

Messages must translate technical errors into visitor-friendly language.

---

## Field-Level Error Behavior

When validation fails:

```text
Submit

↓

Invalid Fields Detected

↓

Error Summary Appears

↓

First Invalid Field Receives Focus

↓

Field Error Displayed
```

Existing user input must remain intact.

---

## Field Error Structure

```html
<div class="form-field form-field--error">
  <label for="email">Email Address</label>

  <input
    id="email"
    name="email"
    type="email"
    aria-invalid="true"
    aria-describedby="email-error"
  >

  <p class="form-field__error" id="email-error">
    Please enter a valid email address.
  </p>
</div>
```

---

## Error Writing Standards

Error messages should:

- Identify the problem
- Use direct language
- Explain how to fix it
- Avoid blame
- Avoid technical codes

Good:

> Your message could not be sent. Check your internet connection and try again.

Avoid:

> Submission failed.

---

## Error Visual Style

Recommended signals:

- Error icon
- Red or deep terracotta accent
- Clear message
- Highlighted field or section
- Retry action when relevant

Do not rely only on red color.

---

## Persistent Errors

Errors requiring visitor action should remain visible until:

- The problem is corrected
- The visitor dismisses the message
- The affected component is reset

---

## Error Recovery Actions

Possible recovery options:

- Try Again
- Review Fields
- Clear Filters
- Reload Content
- Return Home
- Contact the Café
- Select Another Time
- Choose Another Payment Method

---

# WARNING MESSAGES

---

## Purpose

Warnings inform visitors about potential issues before they continue.

Warnings are less severe than errors because the visitor may still proceed.

---

## Appropriate Uses

- Seasonal item availability may vary
- Reservation time is almost full
- Unsaved information may be lost
- Order modification affects price
- Event capacity is nearly reached
- External link opens another website
- Limited café seating during an event

---

## Warning Structure

A warning should include:

1. Warning icon
2. Clear title
3. Explanation
4. Optional action

Example:

> **Limited availability**  
> Seasonal drinks may sell out earlier than expected. Please contact the café before making a special trip.

---

## Warning Visual Style

Recommended signals:

- Amber or muted gold accent
- Warning icon
- Warm neutral background
- Clear text

Warnings should attract attention without feeling alarming.

---

## Warning Interaction

Some warnings are passive.

Example:

> Limited quantities available.

Others require acknowledgment.

Example:

```text
Leave Form

↓

Unsaved Changes Warning

↓

Stay or Leave
```

Warnings requiring a decision should use a confirmation dialog rather than a toast.

---

# EMPTY STATES

---

## Purpose

Empty states explain why content is unavailable and guide visitors toward another useful action.

An empty state is not necessarily an error.

It may represent:

- No search results
- No active promotions
- No upcoming events
- No saved favorites in the future
- No order history in the future
- No available reservation slots

---

## Empty-State Anatomy

Every complete empty state should contain:

1. Optional icon or illustration
2. Title
3. Supporting message
4. Primary recovery action
5. Optional secondary action

---

## Menu Search Empty State

### Title

No menu items found

### Message

Try another keyword or clear your filters to browse the complete menu.

### Primary Action

Clear Filters

### Secondary Action

View Best Sellers

---

## Journal Search Empty State

### Title

No stories match your search

### Message

Try a broader keyword or browse one of our Journal categories.

### Primary Action

Browse All Articles

---

## Seasonal Specials Empty State

### Title

Something new is brewing

### Message

Our next seasonal collection will be announced soon.

### Primary Action

Join the Newsletter

### Secondary Action

Explore Signature Drinks

---

## Events Empty State

### Title

No upcoming events yet

### Message

Coffee workshops and community gatherings will appear here when they are scheduled.

### Primary Action

Subscribe for Updates

---

## Gallery Empty State

### Title

More café moments are coming soon

### Message

Follow Ember & Oak on social media for our latest photos and updates.

### Primary Action

Visit Instagram

---

## Future Favorites Empty State

### Title

No favorite drinks yet

### Message

Save the drinks you love so you can find them quickly later.

### Primary Action

Explore the Menu

---

## Empty-State Accessibility

- Use a heading appropriate to the page structure.
- Use `role="status"` when an empty state appears after filtering.
- Ensure recovery buttons are keyboard accessible.
- Do not communicate the empty condition through imagery alone.
- Keep the message concise and actionable.

---

# LOADING STATES

---

## Purpose

Loading states communicate that the system is working and that the visitor should wait briefly.

---

## Loading-State Types

- Inline Spinner
- Button Loading State
- Section Loader
- Full-Page Loader
- Skeleton Screen
- Progress Indicator
- Future Order Status

---

## Loading Principles

Loading feedback should:

- Appear quickly
- Prevent duplicate actions
- Preserve interface stability
- Explain long waits
- Provide cancellation where appropriate
- Transition smoothly into content or an error state

---

## Button Loading State

Example:

```text
Send Message

↓

Sending...
```

Behavior:

- Disable the button
- Display a spinner
- Preserve the button width
- Prevent repeat submissions
- Announce the loading state when necessary

---

## Section Loading State

Used while loading:

- Menu items
- Journal articles
- Reviews
- Events
- Gallery images
- Future loyalty information

Recommended behavior:

```text
Section Header Remains Visible

↓

Skeleton Cards Display

↓

Content Replaces Skeletons
```

---

## Full-Page Loading

Avoid full-page loading for ordinary page navigation.

Use only when:

- Authentication status must be checked
- A future dashboard requires initial data
- A critical application state must load before display

The public static site should remain immediately usable.

---

## Loading Timeout

If loading exceeds a reasonable duration:

```text
Loading

↓

Timeout

↓

Error Message

↓

Retry Action
```

Do not allow indefinite loading indicators.

---

## Loading Accessibility

- Apply `aria-busy="true"` to the updated region.
- Use visible loading text for meaningful waits.
- Decorative spinners may be hidden from screen readers.
- Do not repeatedly announce small loading changes.
- Restore focus appropriately after loading completes.

---

# SKELETON SCREENS

---

## Purpose

Skeleton screens preserve layout while content is being fetched, improving perceived performance and reducing layout shifts.

---

## Appropriate Uses

Use skeletons for predictable content layouts such as:

- Drink cards
- Article cards
- Review cards
- Event cards
- Gallery grids
- Future dashboard summaries

Do not use skeletons for:

- Tiny actions
- Very short waits
- Unknown page structures
- Form submission feedback

---

## Card Skeleton Structure

```html
<article class="card-skeleton" aria-hidden="true">
  <div class="skeleton skeleton--image"></div>

  <div class="card-skeleton__content">
    <div class="skeleton skeleton--eyebrow"></div>
    <div class="skeleton skeleton--title"></div>
    <div class="skeleton skeleton--text"></div>
    <div class="skeleton skeleton--text skeleton--short"></div>
  </div>
</article>
```

---

## Skeleton Visual Style

Skeletons should use:

- Soft warm-gray or brown tint
- Existing card dimensions
- Existing border radius
- Subtle shimmer
- No distracting contrast

---

## Skeleton Animation

Suggested behavior:

```text
Soft Highlight

↓

Moves Left to Right

↓

Repeats
```

Use a slow, subtle shimmer.

Avoid fast flashing or high-contrast animation.

---

## Reduced Motion

When reduced motion is enabled:

- Disable shimmer
- Display static placeholders
- Preserve the same component dimensions

---

## Skeleton-to-Content Transition

Recommended transition:

```text
Skeleton

↓

Fade Out

↓

Content Fades In
```

The transition should not shift surrounding content.

---

# CONFIRMATION DIALOGS

---

## Purpose

Confirmation dialogs ask visitors to verify an important action before it is completed.

Use them only when the action:

- Cannot easily be reversed
- May cause data loss
- Has financial consequences
- Changes an important booking or order
- Removes saved information

---

## Appropriate Future Uses

- Cancel reservation
- Remove cart items when customization will be lost
- Redeem loyalty points
- Delete saved favorite
- Leave a form with unsaved information
- Cancel an event registration
- Confirm final order submission

---

## Inappropriate Uses

Do not require confirmation for:

- Opening a menu item
- Navigating to another standard page
- Closing an informational modal
- Applying a reversible filter
- Subscribing to the newsletter

---

## Confirmation Dialog Anatomy

1. Clear title
2. Short explanation
3. Primary confirmation action
4. Secondary cancel action
5. Optional close button

---

## Example

### Title

Cancel this reservation?

### Message

Your selected date and time will become available to other guests.

### Primary Action

Cancel Reservation

### Secondary Action

Keep Reservation

---

## Destructive Action Styling

The destructive action should be visually distinct but should not automatically receive focus.

The safest action should usually receive initial focus.

Example:

```text
Keep Reservation
```

---

## Confirmation Dialog Behavior

When opened:

- Lock page scrolling
- Save the previously focused element
- Move focus into the dialog
- Trap focus inside the dialog
- Support Escape to cancel when appropriate
- Hide background content from assistive technology where necessary

When closed:

- Restore scrolling
- Return focus to the original trigger
- Preserve application state unless confirmed

---

## Confirmation Dialog Accessibility

Use:

```html
role="alertdialog"
```

when urgent confirmation is required.

Use:

```html
role="dialog"
```

for ordinary decisions.

The dialog must include:

- `aria-labelledby`
- `aria-describedby`
- Visible focus styles
- Keyboard-operable buttons

---

# COMING SOON MODAL

---

## Purpose

The Coming Soon modal explains that a planned feature is not yet available while keeping the visitor engaged.

It should be used for features intentionally represented in the portfolio prototype, such as:

- Order Ahead
- Reservations
- Loyalty Rewards
- Saved Favorites
- Customer Accounts
- Event Registration
- Article Bookmarking

---

## Coming Soon Principles

The modal should:

- Clearly explain that the feature is planned
- Avoid pretending the feature currently works
- Offer a useful alternative
- Allow immediate dismissal
- Maintain trust

---

## Standard Coming Soon Content

### Eyebrow

Coming Soon

### Title

Online ordering is brewing.

### Message

We’re preparing a simple way to order your Ember & Oak favorites for pickup. For now, explore the menu and visit us in San Jose del Monte.

### Primary Action

Explore Menu

### Secondary Action

Visit Us

---

## Reservation Example

### Title

Table reservations are coming soon.

### Message

Online booking is planned for a future version of the Ember & Oak experience. You may contact the café directly for current seating questions.

### Primary Action

Contact Us

### Secondary Action

Close

---

## Coming Soon Interaction Flow

```text
Visitor Selects Future Feature

↓

Modal Opens

↓

Feature Status Explained

↓

Visitor Selects Alternative Action

or

Closes Modal
```

---

## Coming Soon Modal Behavior

- Open with a subtle fade and scale.
- Lock background scrolling.
- Move keyboard focus into the modal.
- Close with Escape.
- Close through the visible close button.
- Return focus to the original trigger.
- Do not automatically reopen after dismissal.

---

## Optional Newsletter Integration

A future enhancement may allow visitors to request updates.

Example:

```text
Notify Me

↓

Email Form

↓

Subscription Confirmation
```

This should be offered only when the feature has a realistic future release plan.

---

## Coming Soon Accessibility

- Use `role="dialog"`.
- Include an accessible title and description.
- Ensure all actions are keyboard accessible.
- Do not rely on animation to communicate the modal opening.
- Keep the close control clearly labeled.

---

# FEEDBACK COMPONENT RESPONSIVE BEHAVIOR

---

## Desktop

- Toasts appear in the lower-right corner.
- Dialogs remain centered.
- Empty states use compact illustrations and horizontal actions where suitable.
- Skeletons match desktop card layouts.
- Error summaries remain near affected forms.

---

## Tablet

- Toast width adjusts to available space.
- Dialogs maintain comfortable page margins.
- Empty-state buttons may wrap.
- Skeleton grids match tablet columns.

---

## Mobile

- Toasts appear near full-width above the safe area.
- Dialogs may use most of the viewport width.
- Buttons stack vertically where necessary.
- Empty states use concise messages.
- Skeletons use mobile card layouts.
- Error messages remain directly below affected fields.

---

# FEEDBACK ANIMATION STANDARDS

| Component | Entrance | Exit | Duration |
|---|---|---|---:|
| Toast | Fade + Slide Up | Fade + Slide Down | 250–300ms |
| Success Panel | Fade + Scale | Optional Fade | 250ms |
| Error Message | Fade + Slide Down | Fade | 180–220ms |
| Warning Banner | Fade | Fade | 200ms |
| Empty State | Fade | None | 250ms |
| Spinner | Rotation | Immediate | Continuous |
| Skeleton | Shimmer | Fade | Continuous |
| Confirmation Dialog | Fade + Scale | Fade + Scale | 220–280ms |
| Coming Soon Modal | Fade + Scale | Fade | 250ms |

---

# FEEDBACK ACCESSIBILITY CHECKLIST

✓ Success messages use appropriate live regions

✓ Urgent errors use `role="alert"` only when necessary

✓ Error messages are linked to their fields

✓ Keyboard focus moves logically after validation

✓ Toast dismissal controls are accessible

✓ Confirmation dialogs trap focus

✓ Focus returns to the original trigger after modal closure

✓ Loading regions use `aria-busy`

✓ Skeletons are hidden from screen readers

✓ Empty states include text—not only illustrations

✓ Color is never the only status indicator

✓ Reduced-motion preferences are respected

✓ Critical messages do not auto-dismiss too quickly

---

# JAVASCRIPT RESPONSIBILITIES

## Current Portfolio Version

JavaScript should manage:

- Toast creation and dismissal
- Form success feedback
- Form error feedback
- Empty-state rendering
- Loading states
- Skeleton replacement
- Modal opening and closing
- Focus management
- Coming Soon modal behavior

---

## Future Backend Version

JavaScript may additionally manage:

- API response translation
- Retry logic
- Timeout handling
- Real-time order updates
- Reservation confirmations
- Loyalty notifications
- Event registration states
- Offline detection
- Persistent notification history

---

# Suggested JavaScript Modules

```text
js/components/toast.js

js/components/modal.js

js/components/loading.js

js/components/empty-state.js

js/components/feedback.js

js/components/forms.js
```

---

# Suggested Functions

```javascript
showToast()
dismissToast()
showInlineSuccess()
showFieldError()
clearFieldError()
showEmptyState()
showLoadingState()
hideLoadingState()
openConfirmationDialog()
openComingSoonModal()
restoreTriggerFocus()
```

---

# Future Backend Examples

## Online Ordering

```text
Place Order

↓

Loading

↓

Success Confirmation

or

Payment Error

↓

Recovery Action
```

---

## Reservation

```text
Check Availability

↓

Loading Skeleton

↓

Available Times

or

Empty State
```

---

## Loyalty

```text
Redeem Reward

↓

Confirmation Dialog

↓

Processing

↓

Success Toast
```

---

## Events

```text
Register

↓

Loading

↓

Registration Confirmed

or

Event Full Warning

↓

Join Waitlist
```

---

# Feedback Decision Guide

| Situation | Recommended Component |
|---|---|
| Routine action completed | Success Toast |
| Form successfully submitted | Inline Success + Optional Toast |
| Specific field is invalid | Inline Error Message |
| Complete request failed | Error Banner or Toast |
| Visitor should proceed carefully | Warning Message |
| No matching content | Empty State |
| Content is being fetched | Skeleton Screen |
| Small action is processing | Spinner or Button Loading State |
| Important action needs verification | Confirmation Dialog |
| Planned feature is unavailable | Coming Soon Modal |
| Page cannot load | Full Error State |

---

# UX Principles

Every feedback component should answer:

1. What happened?
2. Is the visitor’s information safe?
3. Does the visitor need to do anything?
4. What is the next available action?

Feedback should make the website feel dependable.

Visitors should never be left wondering whether an action succeeded, whether the site is still processing, or how to recover from a problem.

---

# Developer Notes

Feedback components should be created as reusable modules rather than implemented independently on each page.

Visual styling belongs in shared component CSS files, while JavaScript should control state, timing, focus, and dynamic content.

Backend error messages should never be displayed directly to visitors. Technical responses must be translated into clear, human-friendly messages that match the Ember & Oak tone.

All loading, empty, success, warning, and error states should be designed before connecting real backend services. This prevents incomplete experiences when the project later adds Supabase, online ordering, reservations, loyalty features, and event registration.

---

# Part 7 Completion Summary

## Completed Topics

- Feedback System Overview
- Feedback Philosophy
- Feedback Hierarchy
- Message Standards
- Toast Notifications
- Success Messages
- Error Messages
- Warning Messages
- Empty States
- Loading States
- Skeleton Screens
- Confirmation Dialogs
- Coming Soon Modal
- Responsive Behavior
- Animation Standards
- Accessibility Checklist
- JavaScript Responsibilities
- Future Backend Examples
- Feedback Decision Guide

These guidelines establish the complete feedback language for Ember & Oak Coffee Co., ensuring that every system response remains clear, accessible, reassuring, and consistent.

---

**End of Part 7**

# 05_INTERACTION_GUIDELINES.md

# Ember & Oak Coffee Co.
## Interaction Guidelines
### Part 8 — Future Backend Interactions

---

# Future Backend Interaction Overview

## Purpose

The current Ember & Oak Coffee Co. website is intentionally built as a frontend-first portfolio project using HTML, CSS, Vanilla JavaScript, and local JavaScript data.

However, the UI architecture has been designed so it can evolve into a production-ready web application powered by Supabase without requiring a redesign.

This document defines how future backend-powered interactions should behave.

Rather than focusing on database implementation, this document describes the user experience once backend functionality becomes available.

---

# Future Backend Principles

Every backend interaction should:

✓ Feel as responsive as the current frontend

✓ Reuse existing UI components

✓ Preserve user input whenever possible

✓ Clearly communicate loading states

✓ Recover gracefully from failures

✓ Never expose technical error messages

✓ Remain accessible

✓ Maintain Ember & Oak's warm and welcoming personality

---

# Backend Interaction Lifecycle

Every backend interaction should follow a predictable pattern.

```text
User Action

↓

Validation

↓

Loading

↓

Backend Request

↓

Success

or

Failure

↓

User Feedback

↓

Next Action
```

Visitors should always understand what is happening at every step.

---

# AUTHENTICATION

---

## Purpose

Authentication enables personalized experiences such as loyalty rewards, saved favorites, reservations, and online ordering.

Authentication should never interrupt casual browsing.

Browsing the website, reading articles, and exploring the menu should not require signing in.

---

## Authentication Entry Points

Future visitors may sign in from:

- Navigation Bar
- Loyalty Program
- Favorites
- Online Ordering
- Reservations
- Customer Dashboard

---

## Sign Up Flow

```text
Create Account

↓

Enter Details

↓

Validate

↓

Create Account

↓

Email Verification

↓

Welcome Screen

↓

Dashboard
```

---

## Sign In Flow

```text
Sign In

↓

Email

↓

Password

↓

Loading

↓

Dashboard
```

---

## Forgot Password

```text
Forgot Password

↓

Enter Email

↓

Reset Email

↓

Create New Password

↓

Sign In
```

---

## Authentication States

Anonymous Visitor

↓

Authenticated Customer

↓

Premium Member (Future)

---

## Session Handling

Future sessions should:

- Stay signed in securely
- Remember preferences
- Allow manual sign out
- Expire inactive sessions appropriately

---

## Future Backend Tables

- auth.users
- profiles
- user_preferences

---

# FAVORITES

---

## Purpose

Allow customers to save preferred drinks and articles.

---

## Favorite Drink Flow

```text
Drink Card

↓

Favorite Icon

↓

Loading

↓

Saved

↓

Success Toast
```

---

## Remove Favorite

```text
Favorite

↓

Remove

↓

Confirmation

↓

Removed
```

---

## Favorite Articles

```text
Article

↓

Bookmark

↓

Saved Articles
```

---

## Dashboard

Future customers can view:

- Favorite Drinks
- Favorite Articles
- Recently Viewed Items

---

## Future Tables

- favorites
- bookmarks

---

# NEWSLETTER

---

## Purpose

Keep visitors connected through seasonal announcements and café updates.

---

## Subscribe Flow

```text
Enter Email

↓

Validate

↓

Loading

↓

Store Email

↓

Success

↓

Confirmation Email
```

---

## Existing Subscriber

```text
Already Subscribed

↓

Information Toast
```

---

## Future Features

- Email Preferences
- Unsubscribe
- Weekly Newsletter
- Seasonal Promotions

---

## Future Tables

newsletter_subscribers

---

# ORDER TRACKING

---

## Purpose

Allow customers to monitor pickup orders.

---

## Order Flow

```text
Place Order

↓

Payment

↓

Preparing

↓

Ready

↓

Collected
```

---

## Status Timeline

Received

↓

Confirmed

↓

Preparing

↓

Ready for Pickup

↓

Completed

---

## Customer View

Dashboard

↓

My Orders

↓

Order Details

↓

Track Progress

---

## Future Backend

orders

order_items

payments

---

# RESERVATIONS

---

## Purpose

Allow visitors to reserve tables online.

---

## Reservation Flow

```text
Visit Us

↓

Reserve Table

↓

Select Date

↓

Select Time

↓

Guest Details

↓

Availability Check

↓

Confirmation
```

---

## Reservation Management

```text
Dashboard

↓

Upcoming Reservation

↓

Modify

↓

Save
```

---

## Cancellation

```text
Cancel

↓

Confirmation Dialog

↓

Canceled

↓

Success Toast
```

---

## Future Tables

reservations

tables

availability

---

# LOYALTY

---

## Purpose

Reward repeat customers.

---

## Member Dashboard

Displays:

- Current Points
- Available Rewards
- Recent Activity
- Reward Progress

---

## Earn Points

```text
Purchase

↓

Points Calculated

↓

Progress Updated

↓

Toast
```

---

## Redeem Reward

```text
Reward

↓

Confirmation

↓

Redeemed

↓

Updated Balance
```

---

## Birthday Reward

Automatically issued.

Customer receives:

- Notification
- Email
- Dashboard Badge

---

## Future Tables

loyalty_accounts

loyalty_transactions

reward_redemptions

---

# NOTIFICATIONS

---

## Purpose

Keep customers informed about important updates.

---

## Notification Types

Order Ready

Reservation Reminder

Reward Earned

Event Reminder

Newsletter

System Updates

---

## Notification Flow

```text
Event Happens

↓

Notification Created

↓

Displayed

↓

Read

↓

Archived
```

---

## Delivery Methods

Dashboard

Toast

Email

Future Push Notification

---

## Future Tables

notifications

---

# CUSTOMER DASHBOARD

---

## Purpose

Central hub for authenticated customers.

---

## Dashboard Sections

Profile

↓

Orders

↓

Reservations

↓

Favorites

↓

Rewards

↓

Notifications

↓

Settings

---

## Dashboard Navigation

Sidebar on Desktop

Bottom Navigation (Future Mobile App)

---

## Dashboard Loading

```text
Dashboard

↓

Skeleton Cards

↓

Content Loads
```

---

## Future Components

Analytics

Recent Orders

Upcoming Reservations

Recommended Drinks

---

## Future Tables

profiles

orders

reservations

favorites

notifications

---

# REAL-TIME UPDATES

---

## Purpose

Provide live information without refreshing the page.

---

## Future Features

Order Status

Reservation Availability

Reward Balance

Notification Count

Event Capacity

---

## Example

```text
Preparing

↓

Ready for Pickup

↓

Notification

↓

Dashboard Updates
```

---

## JavaScript

Supabase Realtime

WebSockets

---

# OFFLINE MODE

---

## Purpose

Provide a graceful experience when connectivity is lost.

---

## Offline Detection

```text
Connection Lost

↓

Offline Banner

↓

Cached Content

↓

Connection Restored
```

---

## Offline Features

Available

- Browse cached pages
- Read Journal
- View saved menu

Unavailable

- Reservations
- Orders
- Authentication
- Loyalty Updates

---

## Recovery

When connection returns:

```text
Reconnect

↓

Sync

↓

Continue
```

---

# Backend Loading Guidelines

Every backend request should display an appropriate loading state.

Examples

Authentication

↓

Spinner

Reservations

↓

Skeleton

Orders

↓

Progress Timeline

Dashboard

↓

Skeleton Cards

---

# Backend Error Recovery

When backend interactions fail:

1. Preserve user input.

2. Explain the problem.

3. Offer a recovery action.

Examples

Retry

Reload

Try Another Time

Contact Support

---

# Responsive Backend Behavior

## Desktop

Multiple dashboard panels.

Sidebar navigation.

---

## Tablet

Condensed layout.

Responsive tables.

---

## Mobile

Single-column dashboard.

Bottom navigation (future).

Large touch targets.

---

# Security Guidelines

Future backend interactions should:

- Never expose passwords
- Never display database errors
- Protect personal information
- Expire inactive sessions
- Require confirmation for sensitive actions
- Validate all user input on both client and server

---

# Accessibility Checklist

✓ Authentication forms fully keyboard accessible

✓ Notifications announced to screen readers

✓ Dashboard headings follow semantic hierarchy

✓ Loading states use `aria-busy`

✓ Real-time updates use appropriate live regions

✓ Confirmation dialogs trap focus

✓ Offline banner clearly announced

✓ All backend actions remain usable without relying solely on color

---

# JavaScript Responsibilities

## Current Portfolio

- Simulated loading states
- Coming Soon modals
- Local data storage
- Toast notifications

---

## Future Backend

- Supabase Authentication
- Session Management
- API Requests
- Realtime Subscriptions
- Dashboard Rendering
- Notification Handling
- Reservation Management
- Loyalty Calculations
- Offline Detection
- Local Cache Synchronization

---

# Future Module Structure

```text
js/

├── auth.js
├── dashboard.js
├── favorites.js
├── reservations.js
├── loyalty.js
├── orders.js
├── notifications.js
├── realtime.js
├── offline.js
├── profile.js
└── api.js
```

---

# Future Database Mapping

| Feature | Primary Tables |
|----------|----------------|
| Authentication | auth.users, profiles |
| Favorites | favorites, bookmarks |
| Newsletter | newsletter_subscribers |
| Orders | orders, order_items, payments |
| Reservations | reservations, availability |
| Loyalty | loyalty_accounts, loyalty_transactions, reward_redemptions |
| Notifications | notifications |
| Dashboard | profiles + aggregated user data |
| Real-Time Updates | Supabase Realtime subscriptions |
| Offline Mode | Local cache + synchronized backend data |

---

# Backend Interaction Matrix

| Feature | Login Required | Loading | Success | Error Recovery | Real-Time |
|----------|:-------------:|:-------:|:-------:|:--------------:|:---------:|
| Authentication | ✓ | ✓ | ✓ | ✓ | — |
| Favorites | ✓ | ✓ | ✓ | ✓ | ✓ |
| Newsletter | ✗ | ✓ | ✓ | ✓ | — |
| Order Tracking | ✓ | ✓ | ✓ | ✓ | ✓ |
| Reservations | ✓ | ✓ | ✓ | ✓ | ✓ |
| Loyalty | ✓ | ✓ | ✓ | ✓ | ✓ |
| Notifications | ✓ | ✓ | ✓ | ✓ | ✓ |
| Dashboard | ✓ | ✓ | ✓ | ✓ | ✓ |
| Real-Time Updates | ✓ | ✓ | ✓ | ✓ | ✓ |
| Offline Mode | Partial | ✓ | ✓ | ✓ | Sync on reconnect |

---

# UX Principles

Future backend functionality should feel like a natural evolution of the current website—not a separate application.

Every interaction should:

- Respond immediately
- Explain what is happening
- Protect user data
- Provide meaningful feedback
- Recover gracefully from failures
- Maintain the calm, welcoming personality of Ember & Oak

The visitor should always feel in control, whether they are browsing the menu, tracking an order, redeeming loyalty points, or managing a reservation.

---

# Developer Notes

The frontend architecture has intentionally been designed with reusable components, modular JavaScript, and backend-ready data structures. Future Supabase integration should focus on connecting data sources to existing UI patterns rather than redesigning interactions.

Authentication, ordering, reservations, loyalty, notifications, and dashboard features should all reuse the interaction standards established throughout this document to maintain a consistent user experience across the application.

---

# Part 8 Completion Summary

## Completed Topics

- Future Backend Interaction Overview
- Backend Principles
- Authentication
- Favorites
- Newsletter
- Order Tracking
- Reservations
- Loyalty
- Notifications
- Customer Dashboard
- Real-Time Updates
- Offline Mode
- Backend Loading Guidelines
- Error Recovery
- Responsive Behavior
- Security Guidelines
- Accessibility Checklist
- JavaScript Responsibilities
- Module Structure
- Database Mapping
- Backend Interaction Matrix

This concludes **05_INTERACTION_GUIDELINES.md**, providing a complete interaction specification for both the current frontend portfolio and its planned evolution into a fully featured, backend-powered web application.

---

**End of Part 8 — End of 05_INTERACTION_GUIDELINES.md**