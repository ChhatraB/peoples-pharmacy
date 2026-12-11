# People's Pharmacy — Oxford Street, London

**Author / Student:** Chhatra Baral  
**Contact Email:** [chhatra.baral@gmail.com](mailto:chhatra.baral@gmail.com)  
**Qualification:** Gateway Qualifications Level 5 Diploma in Web Application Development  
**Unit:** Unit 1 — User Centric Front End Development (H/617/9937)  
**Live Deployment:** [https://chhatrab.github.io/peoples-pharmacy/](https://chhatrab.github.io/peoples-pharmacy/)  
**GitHub Repository:** [https://github.com/ChhatraB/peoples-pharmacy](https://github.com/ChhatraB/peoples-pharmacy)  

A responsive, accessible, user-centric community pharmacy web portal built with **HTML5**, **CSS3**, and **Bootstrap 5**. The project demonstrates how an independent London community pharmacy can communicate NHS clinical services—including **NHS Pharmacy First**, **Electronic Prescription Service (EPS)** nominations, and **Hypertension Case-Finding**—to diverse local patients and commuters.


## 1. User Experience (UX) Design

### Strategy Plane
* **Target Audience:**
  * Central London residents and office workers seeking rapid walk-in care without GP waiting times.
  * Patients managing long-term conditions who need Electronic Prescription Service (EPS) dispensing and New Medicine Service (NMS) reviews.
  * Older adults and patients with mobility or sensory needs requiring transparent accessibility details.
* **User Goals:**
  1. Quickly check branch opening hours, location, and emergency NHS 111 / 999 signposting.
  2. Verify age and clinical eligibility for the 7 NHS Pharmacy First pathways.
  3. Book a confidential appointment in a private consultation room with minimal friction.

### Scope Plane
* **Core Features:**
  * Persistent emergency medical signposting bar (`999` / `NHS 111`).
  * Dedicated NHS Pharmacy First clinical breakdown with clear age-range indicators.
  * Structured clinical directory table comparing NHS-funded vs. private services.
  * Accessible consultation booking form with HTML5 and Bootstrap validation states.
  * Embedded OpenStreetMap location view and step-free branch accessibility details.

### Structure & Skeleton Planes
* **Information Architecture:** Three-page static site (`index.html`, `services.html`, `contact.html`) connected via a sticky top navigation bar with clear active-page indicators (`aria-current="page"`) and a "Skip to main content" link for screen-reader and keyboard users.
* **Responsive Grid:** Built on Bootstrap 5's 12-column mobile-first grid (`col-md-6`, `col-lg-4`, `col-lg-7`/`col-lg-5`), adapting cleanly from `320px` mobile viewports up to `1440px+` widescreen displays.

### Surface Plane
* **Colour Palette:** Inspired by the NHS Identity Guidelines to foster immediate clinical trust and WCAG 2.1 AA contrast compliance:
  * **NHS Blue (`#005eb8`)** & **NHS Dark Blue (`#003087`)**: Primary navigation, headers, and clinical accents.
  * **NHS Green (`#007f3b`)**: Pharmacy cross emblem and primary call-to-action buttons.
  * **High-Contrast Charcoal (`#212b32`)** on White (`#ffffff`) and Soft Grey (`#f0f4f5`): Body typography exceeding a `12:1` contrast ratio.
* **Typography:** `Inter` sans-serif loaded via Google Fonts with `clamp()` fluid heading scales.

---

## 2. Technologies Used

* **HTML5:** Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`).
* **CSS3:** Custom properties (`:root` variables), Flexbox, transitions, and focus-visible rings (`assets/css/style.css`).
* **Bootstrap 5.3.3:** Responsive layout grid, navbar collapse, tables, and form validation styles (via jsDelivr CDN).
* **Font Awesome 6.5.2:** Accessible decorative clinical icons marked with `aria-hidden="true"` (via Cloudflare CDN).

---

## 3. Testing & Validation

* **W3C Markup Validation:** All three HTML files (`index.html`, `services.html`, `contact.html`) validated with zero errors.
* **W3C CSS Validation:** `assets/css/style.css` validated cleanly against CSS Level 3 + SVG specifications.
* **Accessibility (Lighthouse & WAVE):** Achieved **100/100 Accessibility** score by implementing skip links, explicit `<label for="...">` associations, keyboard focus outlines, and semantic heading hierarchies (`h1` → `h2` → `h3`).
* **Cross-Browser & Device Testing:** Verified on Google Chrome, Mozilla Firefox, Microsoft Edge, and Safari across mobile (`375×812`), tablet (`768×1024`), and desktop (`1440×900`) viewports.

---

## 4. Deployment (GitHub Pages)

1. Push the project files (`index.html`, `services.html`, `contact.html`, `README.md`, and `assets/css/style.css`) to the `main` branch of the GitHub repository.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Access the live deployed site via GitHub Pages.

---

## 5. Credits & Contact

* **Developer & Author:** Chhatra Baral ([chhatra.baral@gmail.com](mailto:chhatra.baral@gmail.com))
* **Clinical Pathway Reference:** Service descriptions and age thresholds reflect NHS England Community Pharmacy Contractual Framework (CPCF) & Pharmacy First clinical pathways.
* **Disclaimer:** This website is an educational frontend development project created by Chhatra Baral for the Level 5 Diploma in Web Application Development and represents a fictional community pharmacy branch.
  
## 6. Reflection & Evaluation

This project enabled me to apply semantic HTML5, CSS3, and Bootstrap 5 to design and build a responsive, multi-page community pharmacy web application for a real-world healthcare context. Through the project, I strengthened my understanding of user-centred information hierarchy, accessible layout design, responsive styling, and client-side form validation.

One challenge was organising NHS Pharmacy First pathways, service eligibility details, and consultation booking into a clear, accessible structure while ensuring consistent paths and styling across multiple pages. This was addressed through semantic markup, custom CSS variables and media queries, clear navigation signposting, and structured form feedback.

In the future I would enhance the application by adding deeper interactive filtering for clinical services, expanding visual wireframes and user-story screenshots in the documentation, conducting broader usability and screen-reader testing, and connecting consultation requests to a live backend service.

Overall, the project successfully demonstrates the user-centric frontend development skills required within Unit 1 and provides a clear, accessible web presence for People's Pharmacy.
