# 💻 HTML & CSS Comprehensive Assignment

## Project Overview

This repository contains the solution for a comprehensive assignment demonstrating mastery of modern **HTML5** and **CSS3** best practices, including advanced layout techniques like **CSS Grid** and **Flexbox**, and dynamic features like fluid typography using `clamp()`.

The repository is structured into two main projects:
1.  **Question 1: InnovateTech Solutions Website** (A complete, responsive marketing website).
2.  **Question 2: Interactive Dashboard Application** (A single-page dashboard featuring a custom theme).

---

## 🎯 Learning Objectives Demonstrated

The following key skills and concepts were successfully implemented and demonstrated throughout the assignment:

* **Semantic HTML5:** Correct use of `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, and `<footer>`.
* **Modern Layouts:** Extensive use of CSS Grid and Flexbox for both macro (page layout) and micro (card/component) design.
* **Responsive Design:** Full responsiveness implemented using a mobile-first approach and `@media` queries.
* **Accessibility (A11y):** Use of proper form labeling, `alt` text, semantic elements, and `aria-hidden` attributes.
* **CSS Best Practices:** Clean, external CSS using custom properties (`:root` variables) for efficient theming.

---

## ✨ Key Features & Modern CSS Implementation

### 1. Question 1: InnovateTech Solutions Website

A responsive, multi-page website for a fictional tech company, featuring a **Cyan/Teal theme** for a modern, professional look.

| Feature | Implementation Details |
| :--- | :--- |
| **Header/Navigation** | Fixed navigation bar using **Flexbox** with a modern hover effect using the `::after` pseudo-element. |
| **Service Cards** | Layout uses **CSS Grid** (`grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`) for fluid card placement. |
| **Layout Structure** | Main page layout structured using **CSS Grid** template areas (`header`, `main`, `footer`). |

### 2. Question 2: Interactive Dashboard Application

A single-page administrative dashboard implemented with a high-contrast, professional **Color-Tile theme** (inspired by the provided design image).

| Modern CSS Feature | Implementation |
| :--- | :--- |
| **Overall Layout** | Full page structure utilizes **CSS Grid** template areas (`sidebar`, `header`, `main`). |
| **Header/Sidebar** | Sticky header and fixed sidebar positioning. Sidebar implements a dark theme using CSS variables. |
| **Statistics Cards** | Implements the **color-tile** design with full-bleed background colors for high visual impact, driven by dedicated CSS variables. |
| **Fluid Typography** | **`clamp()`** function used on primary headings and statistic numbers for optimal fluid scaling across devices. |
| **Responsive Sizing** | **`calc()`** function used to correctly size the main content area relative to the fixed header height (`min-height: calc(100vh - var(--header-height))`). |
| **Form Layout** | The `Add New Product` form uses **CSS Grid** to arrange `fieldset` and `form-group` elements efficiently. |

---

## 📂 Repository Structure

html-css-comprehensive-assignment/ ├── README.md (This file) ├── question1-innovatetech/ │ ├── index.html (Homepage) │ ├── about.html (About Us page) │ ├── contact.html (Contact page with advanced form) │ ├── css/ │ │ └── styles.css (CSS for the website) │ └── images/ (Placeholder assets) └── question2-dashboard/ ├── dashboard.html (The interactive dashboard page) ├── css/ │ └── dashboard.css (CSS for the dashboard) └── images/ (Placeholder assets)
