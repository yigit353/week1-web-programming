# SWE314 Web Programming - Week 1: ByteBooks Bookstore

**Instructor:** Asst. Prof. Yiğit Bekir Kaya
**Course:** SWE314 - Web Programming, Istinye University

## Overview

This project introduces the fundamentals of web development by building a bookstore landing page called **ByteBooks**. The week is split into two sessions, each building on the previous one:

- **Session 1 (`v1/`)** — HTML, CSS, and basic JavaScript: page structure, styling, and a theme toggle
- **Session 2 (`v2/`)** — DOM manipulation, forms, and interactivity: adding/removing books dynamically

The key takeaway from Session 2 is understanding *why* manual DOM manipulation is tedious — and how this motivates the need for frameworks like React and Vue in later weeks.

## Project Structure

```
week1-web-programming/
├── prompts/
│   ├── session1-prompt.md   # Prompt used to generate v1
│   └── session2-prompt.md   # Prompt used to generate v2 (builds on v1)
├── v1/                      # Session 1 output
│   ├── index.html
│   └── styles.css
├── v2/                      # Session 2 output (extends v1)
│   ├── index.html
│   └── styles.css
└── README.md
```

## How to Run

No build tools or installations required. Simply open the HTML file in any modern browser:

1. **Session 1:** Open `v1/index.html` in your browser
2. **Session 2:** Open `v2/index.html` in your browser

## Session 1 — HTML, CSS & Theme Toggle (`v1/`)

**Prompt:** [`prompts/session1-prompt.md`](prompts/session1-prompt.md)

### What You'll Learn

- **Semantic HTML5** — Using `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>` for meaningful page structure
- **CSS Flexbox** — Laying out navigation and book cards side-by-side
- **CSS Styling** — Color schemes, hover effects, transitions, box shadows, responsive design
- **JavaScript Basics** — Toggling a CSS class on `<body>` to switch between light and dark themes

### Features

- Navigation bar with bookstore branding
- Hero section with welcome message
- 3 featured book cards with colored cover placeholders, titles, authors, and prices
- Light/dark theme toggle button

## Session 2 — DOM Manipulation & Forms (`v2/`)

**Prompt:** [`prompts/session2-prompt.md`](prompts/session2-prompt.md)

`v2` was created by copying `v1` and then applying the Session 2 prompt on top of it. All Session 1 features remain intact.

### What You'll Learn

- **Forms & Validation** — Building an HTML form with different input types, reading values with JavaScript, and validating before processing
- **`preventDefault()`** — Stopping the browser's default form submission to handle data in JavaScript
- **DOM Manipulation** — Creating elements (`createElement`), setting properties, and inserting them into the page (`appendChild`)
- **Event Delegation** — Attaching a single event listener to a parent instead of individual listeners on each child
- **CSS Animations** — `@keyframes` for fade-in and fade-out effects
- **Why Frameworks Exist** — Experiencing firsthand how manual DOM updates are error-prone, which motivates React/Vue

### Features Added on Top of v1

- **"Add Your Book" form** — Title, Author, Price, and Genre fields with validation
- **Dynamic book cards** — New books appear in the grid with a fade-in animation
- **Remove buttons** — Every book card (including the original 3) has a red "Remove" button with fade-out animation
- **Live book counter** — "Total Books: X" updates automatically on add/remove
- **Dark mode compatibility** — Form inputs and new cards respect the theme toggle

## How the Prompts Work

The two files in `prompts/` are the AI prompts that were used to generate each version:

1. `session1-prompt.md` was given to an AI assistant to produce the `v1/` code from scratch
2. `session2-prompt.md` was then given to extend `v1/` into `v2/`, adding interactivity while keeping everything from Session 1

Read through both prompts to understand what was requested, then compare with the generated code to see how the requirements map to implementation.

## Things to Pay Attention To

- **Read the JavaScript comments in `v2/index.html`** — They explain each concept in detail and highlight the pain points of manual DOM manipulation
- **Try adding and removing books** — Notice how every state change (counter, DOM, events) must be managed manually
- **Toggle the theme after adding books** — Dynamically created elements also respect dark mode because they use the same CSS classes
- **Compare `v1` and `v2`** — See how the HTML grew and how much JavaScript was needed for relatively simple interactivity
