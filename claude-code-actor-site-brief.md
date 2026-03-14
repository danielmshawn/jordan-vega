# Claude Code Brief: Actor Portfolio Website

## Overview
Build a polished, production-quality portfolio website for a fictional actor named **"Jordan Vega"** — a Los Angeles-based actor with credits in film, TV, theater, and voice-over. This is a demo/showcase site meant to demonstrate best practices for an actor's web presence. Use realistic placeholder content throughout (fake credits, placeholder headshots via https://placehold.co, embedded YouTube placeholder for reel, etc.).

## Framework & Tech Stack
- **Astro** (latest stable) — static site generator, zero client-side JS by default
- **Plain CSS** (no Tailwind, no CSS frameworks) — write clean, custom CSS with CSS custom properties (variables) for theming
- **Vanilla JS only where needed** — mobile nav toggle, lightbox, audio player interactions
- **No React, no Vue, no heavy dependencies**
- Output must be fully static HTML that could be deployed to Netlify, Vercel, or GitHub Pages with zero config

## Design Direction: Bold & Expressive
- **Typography-driven**: Use a strong display/serif font for headings (pull from Google Fonts — something like "Playfair Display", "DM Serif Display", or "Libre Baskerville") paired with a clean sans-serif body font ("Inter", "DM Sans", or "Work Sans")
- **Color palette**: Deep charcoal or off-black background sections contrasted with bright white sections. One bold accent color (a warm amber/gold, or a rich coral — pick something that pops but feels intentional, not garish)
- **Generous whitespace** even though it's bold — let elements breathe
- **Subtle motion**: CSS transitions on hover states, smooth scroll behavior, maybe a subtle fade-in on scroll for sections (use Intersection Observer, no heavy animation libraries)
- **Photography-forward**: The design should be built around large images. Headshots and stills should feel like they belong in a magazine layout
- **Mobile-first responsive design** — must look great on phone, tablet, and desktop
- **Overall feel**: Think "actor who takes their craft seriously" — not flashy Hollywood, more like an editorial portfolio. Confident, clean, with personality

## Site Structure (Single Page with defined sections + anchor nav)

### 1. Navigation
- Fixed/sticky top nav bar
- Logo/name on left, section links on right
- Hamburger menu on mobile
- Smooth scroll to anchored sections
- Nav should be semi-transparent or blur-background, becoming solid on scroll

### 2. Hero Section
- Full-viewport height
- Large cinematic background image (use a placehold.co image, 1920x1080)
- Actor's name as large display type, overlaid
- One-line tagline/type description underneath (e.g., "Actor · Voice Artist · Storyteller")
- A "Watch My Reel" CTA button that scrolls to or triggers the reel section
- Subtle parallax or Ken Burns effect on the background image (CSS only if possible)

### 3. Showreel Section
- Embedded video player (use a YouTube embed placeholder or a styled placeholder block)
- Section heading: "Reel"
- Brief description text underneath: 1-2 sentences about the reel
- Clean centered layout, generous padding

### 4. Headshot Gallery
- Section heading: "Gallery"
- Grid of 6-8 headshot images (use placehold.co at 800x1000 portrait ratio)
- CSS grid layout — 2 columns on mobile, 3-4 on desktop
- Lightbox on click (build a simple vanilla JS lightbox, no library)
- Images should have subtle hover effects (slight scale + shadow)

### 5. Resume / Credits
- Section heading: "Credits"
- Organized by category with clear visual hierarchy:
  - **Film** (3-4 credits)
  - **Television** (3-4 credits)
  - **Theater** (3-4 credits)
  - **Voice-Over** (2-3 credits)
- Each credit should show: Project Title, Role, Director/Network/Studio
- Use a clean table or structured list layout — NOT a boring plain text resume dump
- Include a "Download Full Resume (PDF)" button (link to a placeholder #)

### 6. Voice-Over Demo Section
- Section heading: "Voice-Over Demos"
- Custom-styled audio player(s) — at least 2-3 demo clips
- Each demo should have: a title label (e.g., "Commercial Demo", "Animation Demo", "Narration Demo"), a styled play/pause button, a progress bar, and a duration display
- Use the HTML5 `<audio>` element under the hood but fully custom-styled (hide default controls)
- Use placeholder/silent audio files or generate short tone files — the UI and interaction design is what matters
- This section should feel polished and intentional, not like an afterthought

### 7. About / Bio
- Section heading: "About"
- Split layout: large photo on one side, bio text on the other (stacks on mobile)
- 2-3 paragraphs of realistic actor bio copy (generate this — LA-based, trained at a conservatory, range of credits, special skills, etc.)
- Should feel warm and personal, not corporate

### 8. Contact / Representation
- Section heading: "Contact"
- Display representation info:
  - Theatrical Agent: [Fake agency name, agent name, email, phone]
  - Commercial Agent: [Fake agency name, agent name, email, phone]
  - Voice-Over: [Fake agency name, agent name, email, phone]
- Also include a simple contact form (Name, Email, Message, Submit button) — it doesn't need to actually send, just be styled and functional-looking
- Social media icon links in a row (Instagram, IMDb, Vimeo — use # hrefs)

### 9. Footer
- Actor's name
- "© 2026 Jordan Vega. All rights reserved."
- Repeat social links
- Minimal and clean

## Code Quality Standards
- **Semantic HTML5** throughout (proper use of `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, etc.)
- **Accessibility**: proper alt text on all images, ARIA labels on interactive elements, keyboard-navigable, sufficient color contrast ratios
- **SEO basics**: proper meta tags, Open Graph tags, descriptive `<title>`, structured heading hierarchy (only one `<h1>`)
- **Performance**: optimize for Lighthouse score 90+ (lazy load images below the fold, minimal JS, no render-blocking resources)
- **Clean, well-commented code** — organized CSS with clear sections, BEM-style or other consistent naming convention
- **CSS custom properties** for all colors, fonts, and spacing values so the theme can be easily swapped later

## File/Folder Structure
Keep it clean and logical:
```
/src
  /layouts
    BaseLayout.astro
  /components
    Nav.astro
    Hero.astro
    Reel.astro
    Gallery.astro
    Credits.astro
    VoiceDemo.astro
    About.astro
    Contact.astro
    Footer.astro
    Lightbox.astro
  /styles
    global.css
    variables.css
  /pages
    index.astro
/public
  /images (placeholder images)
  /audio (placeholder audio files)
```

## Final Checklist Before You're Done
- [ ] Site runs with `npm run dev` with no errors
- [ ] All sections render and are navigable
- [ ] Mobile responsive at 375px, 768px, and 1440px+ breakpoints
- [ ] Lightbox opens and closes
- [ ] Audio players have functional play/pause UI
- [ ] Smooth scroll works on nav links
- [ ] Hover states on all interactive elements
- [ ] No horizontal scroll issues on any breakpoint
- [ ] CSS variables are set up so I could swap the color palette easily
- [ ] Code is clean and well-organized

Build the entire site. Don't stop and ask me questions — make decisions and execute. If you're unsure about a design detail, go with whatever looks best. I want to see the finished product.
