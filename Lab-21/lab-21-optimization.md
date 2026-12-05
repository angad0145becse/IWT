# Lab 21 Journal: Responsive Checks and Media Optimization

Testing `initial-drafts/lab-21-draft.html` in Chrome Device Mode exposed major layout and asset-loading problems. At `360px` mobile width, the fixed `.container { width: 980px; }` rule and `<video width="900">` forced wide horizontal scrolling, while un-sized images jumped around during load. I rebuilt the page in `lab-21.html` and verified it across `360px` (mobile), `768px` (tablet), and `1280px` (desktop) viewports.

## Step-by-Step Improvements in `lab-21.html`

1. **Fluid Container and Mobile Breakpoint:** I added the viewport meta tag, applied `box-sizing: border-box` globally, and replaced `.container { width: 980px; }` with a semantic `<main>` set to `width: min(92%, 960px)`. Setting `width: 100%; height: auto;` on `img` and `video` stopped media from overflowing narrow viewports, and a `@media (max-width: 600px)` rule scaled down `header h1` to `1.4rem` and tightened `.media-card` padding to `1rem`.
2. **Consolidating Duplicate Stylesheets:** The draft split styling across two separate `<style>` tags in `<head>`. I merged all rules into one clean `<style>` block in `lab-21.html` to simplify parsing and maintenance.
3. **Art-Directed Hero Image and Loading Priority:** For the campus entrance banner, I added `<link rel="preload" as="image" href="campus.jpg" type="image/jpeg">` in `<head>` and wrapped the image in a `<picture>` element. Viewports at or below `600px` receive `campus-small.jpg`, while wider screens load `campus.jpg`, with `fetchpriority="high"` on the fallback `<img>` (`693x442`) and proper `alt` text.
4. **Lazy Loading Below the Fold:** The Rangrezz festival image (`event-fest.webp`, `1024x346`) sits lower on the page, so I added `loading="lazy"` and `decoding="async"` along with descriptive `alt` text so it does not delay the first paint.
5. **Preventing Layout Shifts and Heavy Video Preloads:** In `initial-drafts/lab-21-draft.html`, `<video>` used `preload="auto"`, pulling video bytes immediately on page open. In `lab-21.html`, I added explicit `width` and `height` attributes on all media plus `aspect-ratio: 16 / 9` on `video`, switched to `preload="metadata"`, added `poster="campus.jpg"` and `playsinline`, and listed `highlights.webm` ahead of `highlights.mp4`.

Re-checking DevTools Network and Layout Shift behavior after these changes confirmed zero horizontal overflow on `360px` mobile and faster initial rendering.
