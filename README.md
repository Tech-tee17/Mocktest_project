# 🎓 GEL Mock Test — Bowen University

An interactive, responsive, client-side examination preparation tool designed specifically for Bowen University students taking **GEL 301** and **GEL 304** (Godliness, Excellence, and Leadership). 

This application features a curated pool of **100 exam-standard questions** covering all core modules, enabling students to configure personalized mock exams, track performance analytics, and review detailed academic explanations.

---

## 🚀 Live Demo
*Deploy this repository to GitHub Pages with a single click to make it accessible to students on any device.*

---

## ✨ Features

*   **Comprehensive Question Pool:** 100 questions drawn directly from official course materials across 5 core topics:
    *   📚 Leadership (26 Questions)
    *   🧘 Stress Management (22 Questions)
    *   ⚖️ Conflict Resolution (20 Questions)
    *   🎯 Team Motivation &amp; Delegation (17 Questions)
    *   ✍️ Academic Writing (15 Questions)
*   **Highly Configurable Test Engine:
    *   Targeted Study: Filter mock tests by specific topics or mix all topics for a full-scale exam simulation.
    *   Custom Lengths: Select test sizes of 10, 20, 40, or all 100 questions.
    *   Adjustable Pacing: Dynamic timer options (30s, 60s, 90s, or untimed modes) with visual alerts for urgent countdowns.
    *   Question Shuffling: Choose randomized question sequencing to maximize retrieval practice or fixed ordering for structural review.
*   Real-time Interaction &amp; Analytics:
    *   Instant visual feedback on selected answers (Correct/Incorrect/Revealed states).
    *   Dynamic, non-blocking countdown timers and animated progress tracking bars.
    *   Inline academic explanations mapping out key definitions, scriptural foundations (e.g., Genesis, Luke), and scholarly frameworks (e.g., Maxwell, Hersey &amp; Blanchard).
*   Granular Performance Breakdown:
    *   70% passing threshold indicator with specialized pass/fail grading states.
    *   Categorized topic-by-topic percentage performance cards to highlight specific study weak spots.
    *   Comprehensive end-of-test answer review lists detailing every skipped or missed item.

---

## 🛠️ Architecture &amp; Tech Stack

The application relies strictly on a **zero-dependency, serverless, single-file architecture**. Everything is bundled inside a semantic HTML5 file, making it exceptionally fast, secure, offline-capable, and completely free to host.

*   Markup: Semantic HTML5 structure.
*   Styling (CSS3): 
    *   Modern CSS Custom Properties (`:root` variables) for institutional branding (Bowen Navy `#0f1f3d` &amp; Gold `#c9943a`).
    *   Responsive Grid and Flexbox layouts optimized for mobile devices, tablets, and desktops.
    *   Performant Hardware-Accelerated Keyframe Animations (`fadeUp`) for state transitions.
*   **Typography:** Google Fonts integration featuring *Playfair Display* for editorial headings and *DM Sans* for highly legible interface controls and question data.
*   **Engine (Vanilla JavaScript):** Pure ECMAScript arrays, objects, event handlers, and DOM manipulation routines executing exclusively on the client's browser.

---

## 📦 Installation &amp; Local Setup

Since this application runs entirely in the browser, setting it up locally takes seconds:

1. Clone the repository:
```bash
   git clone [https://github.com/YOUR_USERNAME/gel-mock-test.git](https://github.com/YOUR_USERNAME/gel-mock-test.git)

📄 License
This educational utility tool is open-source. Feel free to fork, customize, modify questions, or distribute it to help students maximize their performance in Bowen University GEL examinations.
