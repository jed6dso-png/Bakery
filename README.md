# Golden Crust Bakery - Web Design Project

Welcome to the **Golden Crust Bakery** web design project! This repository contains a fully responsive, premium, multi-page bakery website built with pure HTML5, CSS3, and Vanilla JavaScript.

## 🌟 Project Features

- **Premium Design:** Luxury aesthetic with 24-32px rounded corners, glassmorphism UI, and soft shadow layering.
- **Color Palette:** Warm coffee and bakery-inspired tones (Deep Coffee Brown, Soft Cream, Golden Accent).
- **Responsive Navigation:** Sticky glassmorphic navbar with mobile hamburger menu drawer.
- **Interactive Menu:** Real-time category filtering using Vanilla JS.
- **Animations:** Smooth scroll reveal keyframe animations on all pages.
- **Pages:**
  - `index.html` - Home page (Hero, Featured Products, Story, Gallery, Testimonials).
  - `about.html` - About page (Company Story, Timeline, Meet the Bakers, Baking Process).
  - `menu.html` - Interactive Menu with filters.
  - `contact.html` - Contact Form, Embedded Maps, and FAQ accordion.

## 📁 Folder Structure

```
Bakery-Website/
├── index.html
├── about.html
├── menu.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

*(Note: High-quality Unsplash image URLs are used directly in the HTML to ensure fast loading and premium visuals without bloating the repository size.)*

---

## 🎓 Git Assignment Practical Guide

This project was generated specifically to fulfill a Git & GitHub practical assignment. Follow these steps in your terminal to complete your assignment:

### Step 1: Initialize Git and Make Your First Commit
Open your terminal in this folder (`C:\Users\jedds\Documents\Bakery web`) and run:
```bash
git init
git add .
git commit -m "Initial commit: Add Golden Crust Bakery base project (HTML, CSS, JS)"
```

### Step 2: Create a Feature Branch
The assignment requires a feature branch. Let's create one called `feature-gallery`:
```bash
git checkout -b feature-gallery
```

### Step 3: Make Meaningful Commits
You can make a small edit (e.g., adding a new image to the gallery in `index.html`, or just adding a comment to `style.css`), then commit it:
```bash
git add .
git commit -m "feat: enhance gallery section on homepage"
```

### Step 4: Merge Feature Branch to Main
Switch back to your main branch and merge the feature branch:
```bash
git checkout main
git merge feature-gallery
```

### Step 5: Push to GitHub
Create a new, empty repository on GitHub, then link it and push your code:
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
git branch -M main
git push -u origin main
```

---

## 🛠️ Technology Stack
- **HTML5:** Semantic layout
- **CSS3:** Flexbox, CSS Grid, Custom Properties (Variables), Transitions, Keyframe Animations
- **JavaScript (Vanilla):** DOM manipulation, IntersectionObserver (for scroll reveal)

> Designed as a high-end artisan bakery experience inspired by modern luxury cafe interfaces.
