# Facebook Clone — Frontend Recreation

A pixel-accurate, fully responsive recreation of the **Facebook Login Page** and **Homepage (News Feed)** built with pure **HTML5**, **CSS3**, and **vanilla JavaScript** — zero frameworks, zero dependencies.

---

## 🚀 Live Preview

Open `index.html` in any modern browser — no build step, no server required.

```
facebook-clone/
└── index.html   ← Start here (Login page)
```

Then log in (any email + 6+ char password) to be redirected to `home.html`.

---

## 📁 Project Structure

```
facebook-clone/
├── index.html          ← Facebook Login page
├── home.html           ← Facebook Homepage (News Feed)
│
├── css/
│   ├── shared.css      ← CSS custom properties, reset, shared utilities
│   ├── login.css       ← Login page–specific styles
│   └── home.css        ← Homepage–specific styles (nav, feed, sidebars, etc.)
│
├── js/
│   ├── login.js        ← Login page interactivity & validation
│   └── home.js         ← Homepage interactivity (likes, comments, modals, etc.)
│
└── README.md           ← This file
```

---

## ✨ Features

### Login Page (`index.html`)
| Feature | Detail |
|---|---|
| **Responsive layout** | Two-column (desktop) → stacked (mobile ≤ 900px) |
| **Form validation** | Email/phone regex check, password minimum length, field-level red error messages |
| **Login simulation** | Spinner + "Logging in…" state → realistic error response (demo mode) |
| **Show/Hide password** | Toggle between `•••` and plain text |
| **Forgot Password modal** | Input validation + success toast |
| **Sign Up modal** | Full registration: name, contact, password, auto-populated DOB dropdowns, gender radio group, legal copy |
| **Toast notifications** | Accessible `aria-live` banner |
| **Keyboard accessible** | Escape closes modals, Enter submits forgot-password |
| **Smooth animations** | Staggered fade-in on page load |

### Homepage (`home.html`)
| Feature | Detail |
|---|---|
| **Sticky top navigation** | Logo, expandable search bar, 5 nav tabs with active state + badges, action buttons |
| **Notification dropdown** | Live notifications with unread state, "Mark all read" functionality |
| **Profile dropdown** | Account menu with logout (redirects to login) |
| **Stories row** | Horizontally scrollable story cards with gradient backgrounds |
| **Post composer** | Click to open Create Post modal |
| **Create Post modal** | Textarea with character detection, audience selector, add-to-post options |
| **4 demo posts** | Text post, image/visual post, quote post, link-preview post |
| **Like button** | Toggle liked state, updates reaction count and icon |
| **Comments** | Submit on Enter, live comment injection, updates comment count |
| **Share button** | Toast feedback |
| **Post more menu** | Context menu with Save / Hide / Report actions |
| **Left sidebar** | Profile link, navigation items, shortcuts section, footer links |
| **Right sidebar** | Sponsored ads, birthday card, online contacts list with video/search actions |
| **Mobile bottom nav** | Full-width bottom tab bar replacing sidebars on small screens |

### Responsive Design
| Breakpoint | Layout |
|---|---|
| ≥ 1200px | Full 3-column layout (left sidebar + feed + right sidebar) |
| 980px – 1199px | Narrower sidebars, compressed nav |
| 720px – 979px | 2-column (left sidebar + feed only) |
| < 720px | Single-column feed + mobile bottom nav (sidebars hidden) |
| < 480px | Full-bleed posts, no card radius, optimised padding |

---

## 🛠 Technical Highlights

- **No external JS libraries** — 100% vanilla JavaScript
- **CSS custom properties** (`var(--fb-blue)`, `var(--shadow-md)`, etc.) for a consistent, maintainable design system
- **`novalidate` + custom JS validation** for full control over UX error messaging
- **Accessibility**: `role`, `aria-modal`, `aria-label`, `aria-live`, `aria-pressed`, `aria-selected`, keyboard navigation
- **Progressive enhancement**: All content readable without JS
- **XSS protection**: `escapeHTML()` sanitises user-generated comment text
- **Semantic HTML**: `<header>`, `<main>`, `<aside>`, `<nav>`, `<article>`, `<section>`, `<footer>`
- **Google Fonts** (Nunito) for polished typography

---

## 🔧 How to Run

```bash
# Clone / download the project
git clone <your-repo-url>
cd facebook-clone

# Open in browser
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Works fully offline. Internet connection loads the Google Font (Nunito) for best typography.

---

## ⚠️ Disclaimer

This project is created solely as a **frontend skills demonstration** for a web development internship assignment at Cappricio Securities. It is not affiliated with, endorsed by, or connected to Meta Platforms, Inc. No user data is collected, stored, or transmitted.

---

*Submitted for Cappricio Securities — Web Development Intern Assignment*
