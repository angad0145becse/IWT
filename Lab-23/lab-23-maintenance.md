# Lab 23 Journal: Post-Deployment Maintenance Log

During a post-deployment review of `initial-drafts/lab-23-draft.html`, I found stale academic dates, broken links, unclosed markup, low-contrast navigation text, and a rigid desktop-only body width. I resolved each item in `lab-23.html` while keeping the page layout lightweight and consistent.

## Maintenance Steps Completed

1. **Refreshing Outdated Session Content:** The draft header and announcement list still referenced the `2025-2026` academic session and carried a footer stamp of `November 2025`. In `lab-23.html`, I updated both the header and announcements to `2026-2027`, noted that course and support links are verified, and updated the footer to `Last Updated: December 2026`.
2. **Repairing Broken Navigation Targets:** In `initial-drafts/lab-23-draft.html`, the "Home" link pointed to a missing `home-old.html` and "Student Support" jumped to a non-existent `#support-old` anchor. I updated `<nav aria-label="Main navigation">` in `lab-23.html` to point to valid lab pages: `lab-22.html` (Home), `lab-08.html` (Courses), and `lab-10.html` (Student Support).
3. **Validating HTML5 and CSS3 Structure:** The first `<li>` inside the announcements list had no closing `</li>` tag, and `<head>` lacked both a responsive viewport tag and `<meta name="description">`. In `lab-23.html`, I added the missing meta tags, enforced `* { box-sizing: border-box; }`, closed every list item, and wrapped `campus.jpg` inside `<figure>` and `<figcaption>` elements.
4. **Improving Keyboard and Contrast Accessibility:** The draft styled `nav a` in `#64748b` over a `#0f2947` background, making links faint and hard to read. I changed `nav a` to underlined `#ffffff`, added a `.skip-link` targeting `#main-content`, added `a:focus-visible` with a visible `3px solid #d97706` outline, and added descriptive `alt` text, `width="693"`, `height="442"`, and `loading="lazy"` on `campus.jpg`.
5. **Fixing Mobile Responsiveness:** Removing `width: 900px` from `body` and setting `width: min(92%, 860px)` on `<main>`, `flex-wrap: wrap` on `nav ul`, and `max-width: 100%; height: auto;` on `img` eliminated horizontal overflow on narrow phone viewports.

Testing `lab-23.html` afterward confirmed valid HTML structure, readable navigation contrast, full keyboard tab visibility, and clean wrapping on mobile screens.
