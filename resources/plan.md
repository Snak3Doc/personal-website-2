# Plan: Portfolio Website HTML Skeleton

## Objective
Generate a single, professional, semantic **HTML5 skeleton** for Ben's portfolio website, based on the attached `wireframe.png`. This is a structure-only pass: **no CSS and no JavaScript**, and no external libraries/frameworks of any kind (no Bootstrap, Tailwind, jQuery, etc.). All elements must use clear, high-quality `id` and `class` names so the structure is ready for styling and scripting in later steps.

## Reference
Use `wireframe.png` as the visual source of truth for layout, containers, and content placeholders. Match the structure shown (header/nav, hero, and three stacked sections) — do not invent additional sections or content blocks beyond what's described below.

## General Requirements
- Output a single `index.html` file.
- Use semantic HTML5 elements wherever appropriate (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<figure>`, etc.) instead of generic `<div>`s where a semantic tag fits.
- Every major container/element should have a descriptive `id` or `class` (or both, where appropriate — `id` for unique/single-use elements like landmark sections, `class` for reusable/styleable elements like buttons or cards).
- Use **kebab-case** for all `id` and `class` names (e.g. `hero-heading`, `nav-link`).
- Include an empty `<head>` with only the essentials: `<meta charset>`, `<meta viewport>`, and a `<title>` placeholder (e.g. "Ben's Portfolio") — no linked stylesheets or scripts.
- Add light HTML comments above each major section (header, hero, portfolio, about, contact/footer) to mark boundaries for future editing.
- No inline styles, no `style` attributes, no `<script>` tags.
- No placeholder image files — use a plain `<img>` tag with an empty/placeholder `src` and a meaningful `alt` attribute, or a generic `<div>`/`<figure>` placeholder where the wireframe shows an image icon.

## Structure Breakdown (per wireframe)

### 1. Header / Navigation
- `<header id="site-header">` wrapping the whole top bar.
- Logo block: `<div class="logo">` containing a placeholder image (`<img class="logo-icon">`) and site title text "Ben's Portfolio" (`<span class="logo-text">` or similar).
- `<nav id="main-nav">` containing an unordered list of nav links:
  - `<ul class="nav-list">`
  - Three `<li class="nav-item">` items: Portfolio, About Me, Contact
  - Each link is an `<a class="nav-link" href="#...">` pointing to the matching section ID below:
    - Portfolio → `#portfolio-section`
    - About Me → `#aboutme-section`
    - Contact → `#contact-section`

### 2. Hero Section
- `<section id="hero-section" class="hero">` directly below the header.
- Two-column layout inside:
  - `<div class="hero-image-wrapper">` containing a placeholder `<img class="hero-image">` (matches the mountain/sun placeholder graphic in the wireframe).
  - `<div class="hero-content">` containing:
    - `<h1 class="hero-heading">HEADING</h1>`
    - `<p class="hero-paragraph">` placeholder paragraph text
    - `<button class="hero-cta-button" type="button">Showcase</button>` (a button, not a link, since it's described as an action/CTA in the wireframe)

### 3. Portfolio Section
- `<section id="portfolio-section" class="content-section">`.
- Leave this section as an **empty container** — no project cards or repeated items yet.
- Include a heading placeholder (e.g. `<h2 class="section-heading">Portfolio</h2>`) and a single empty wrapper `<div class="portfolio-grid">` ready to receive items later.

### 4. About Me Section
- `<section id="aboutme-section" class="content-section">`.
- Include a heading placeholder `<h2 class="section-heading">About Me</h2>` and an empty content wrapper `<div class="aboutme-content">` for future text/image content.

### 5. Footer / Contact Section
- The contact section **is** the footer — do not create a separate `<footer>` wrapping a `<section>`; instead:
- `<footer id="contact-section" class="site-footer">`.
- Include a heading placeholder `<h2 class="section-heading">Contact</h2>` and an empty content wrapper `<div class="contact-content">` for future contact form/details.

## Anchor Linking
- Nav links in the header must use working in-page anchor hrefs matching the section IDs exactly:
  - `href="#portfolio-section"`
  - `href="#aboutme-section"`
  - `href="#contact-section"`
- No `href="#"` placeholders — all three must resolve to real IDs present in the document.

## Out of Scope (do not do these)
- No CSS file, `<style>` block, or style attributes.
- No JavaScript file or `<script>` block.
- No external frameworks, libraries, CDNs, or font imports.
- No real images, icons, or asset files — placeholders only.
- No populated portfolio cards/items — portfolio section stays structurally empty.

## Deliverable
A single `index.html` file containing the full skeleton described above, validated as well-formed semantic HTML5, with no styling or scripting dependencies.
