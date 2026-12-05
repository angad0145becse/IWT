# Lab 24 Journal: Campus Connect Capstone Walkthrough

For the final project in `lab-24.html` ("Campus Connect | Chitkara University Student Portal"), I combined semantic HTML5, custom CSS3 variables and motion rules, Bootstrap `5.3.3` components, accessibility controls, and relative asset packaging into one student portal.

## Walkthrough of Integrated Modules

1. **Metadata, Theme Tokens, and Accessibility Foundation:** The document head defines `<meta name="description">`, `keywords`, `author`, and a local `favicon.png`. Custom CSS variables (`--brand-dark: #17365d`, `--brand-mid: #1d6fa5`, `--surface-bg: #f6f8fb`) keep colors consistent across the hero banner and footer. A `visually-hidden-focusable` skip link jumps straight to `#main`, interactive controls share a `3px solid #f59e0b` `:focus-visible` outline, and `@media (prefers-reduced-motion: reduce)` turns off card hover transitions for users who disable motion.
2. **Navigation and Gradient Hero Banner:** A sticky Bootstrap navbar (`navbar-expand-lg navbar-dark bg-dark`) collapses into `#mainNav` on smaller screens and links to `#resources`, `#schedule`, `#events`, and `#feedback`. Below it, the `.hero` header uses `.badge-featured::before` to prepend `"ACTIVE "` via CSS before "Chitkara University", paired with primary action links.
3. **Bootstrap Grid, Cards, and Schedule Table:** Inside `#resources`, three `.resource-card` articles sit in a responsive `col-12 col-md-4` grid with subtle hover lift (`translateY(-5px)`). Under `#schedule`, a `.table-responsive` Bootstrap table tracks Units 1 through 3 with status badges.
4. **Lazy-Loaded Event Media:** The `#events` section displays `campus.jpg` (`693x442`) and `event-fest.webp` (`1024x346`) inside a two-column `col-12 col-md-6` layout. Both images carry descriptive `alt` text, explicit `width` and `height` attributes, `loading="lazy"`, and the `.event-thumb` class (`height: 210px; object-fit: cover;`).
5. **Validated Feedback Form with Live Status:** Under `#feedback`, `#feedbackForm` enforces HTML5 constraints (`required`, `minlength`, `type="email"`) on `#studentName`, `#studentEmail`, and `#comments`. Submitting the form runs a small inline script that greets the student in `#status` (`role="status"` and `aria-live="polite"`) and resets the fields.

## Verification and Hosting Notes

Before publishing, I checked `lab-24.html` across desktop and mobile widths, tested the collapsible menu and form feedback message, and inspected the DevTools Network tab to verify `favicon.png`, `campus.jpg`, `event-fest.webp`, and the Bootstrap CDN files load cleanly. When deploying to GitHub Pages, upload `lab-24.html` (renamed `index.html` if used as the site root) together with `favicon.png`, `campus.jpg`, and `event-fest.webp` so all relative links stay intact.
