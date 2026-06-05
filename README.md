# Construction Mockup — Axis Builds (Pvt) Ltd

A premium, highly interactive single-page pitch mockup website for **Axis Builds (Pvt) Ltd**, a trusted construction partner in Zimbabwe. This site is designed with a modern industrial blueprint aesthetic, combining clean geometry, structural symbols, and premium editorial layouts.

## 🔗 Live Site
The site is deployed and hosted live on GitHub Pages:
**[View Live Pitch Mockup](https://iamtakura.github.io/Construction-Mockup/)** *(URL matches the GitHub Pages site location)*

---

## 🎨 Key Design Decisions

### 1. The Blueprint Identity
* **Grid Background:** A subtle fixed blueprint background grid (`40px 40px` dimensions) spans the entire body, providing a raw structural feel without being distracting.
* **Accent Watermarks:** The contact section features a massive partially cropped **"AB" monogram** watermark using transparent outlines (`-webkit-text-stroke`).
* **Grid Tick Marks & Angles:** The Hero section features a vertical axis line with measurement tick marks along the left side, and a thick outlined geometric right angle in the bottom-right corner representing structural framing.

### 2. Mixed Typography
* Every section heading combines solid filled text (`var(--text-primary)`) with outlined/ghost text (`-webkit-text-stroke: 2px var(--accent)`) using **Barlow Condensed 900** at fluid sizes (`clamp(52px, 8vw, 110px)`).
* Small, tracked uppercase labels (e.g. `// WHAT WE BUILD` in **Outfit**) sit above each title to reference engineering schema labels.
* Nav logo features bracket styling: `[AB] Axis Builds`.

### 3. Arrow Indicators
* Each section heading is paired with a circular arrow indicator. The arrow is drawn using inline SVGs pointing down-right inside a circular container, creating an architectural blueprint drawing symbol feel.

### 4. Spec-List Services
* Replaced standard service grids with a structured full-width spec list.
* Large outlined numbers (01–06) with border-bottom dividers and high-contrast row-hover background transitions highlight individual offerings.

### 5. Asymmetric Editorial Grid
* Instead of uniform project rows, projects are displayed in a modern asymmetric showcase layout (Row 1: 60/40; Row 2: 50/50).
* Hover overlays fade down to reveal high-contrast tag headers, titles, and a custom action button (`View →`).
* Fully functional tab filters (`ALL`, `CONSTRUCTION`, `INFRASTRUCTURE`) let users filter projects.

### 6. Interactive & Responsive
* Built using plain HTML5, vanilla CSS3, and native vanilla JavaScript.
* **Scroll Animations:** Native Intersection Observer triggers smooth stagger-delayed fade-up transitions as you scroll.
* **Responsive Breakpoints:** Fully mobile-friendly; layout columns stack vertically, vertical text is hidden, and grid columns adjust automatically for small screens.
