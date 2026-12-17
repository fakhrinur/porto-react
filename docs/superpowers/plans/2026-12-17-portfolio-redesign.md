# Portfolio Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Redesign the portfolio app strictly adhering to `DESIGN.md`: solid colors only (no gradients), no emojis, icon SVG support, smooth scroll motion, and active click motion feedback.

**Architecture:** Update typography in HTML/CSS to IBM Plex Sans + JetBrains Mono, remove all gradient utilities (`.text-gradient`, radial background glows), ensure solid surface tokens, enhance click micro-interactions (active scaling/feedback), and maintain robust scroll reveal.

**Tech Stack:** React 19, Vite, Tailwind CSS v4, Lucide React, TypeScript.

**Spec:** `DESIGN.md` and `design-system/lumen/MASTER.md`.

## Global Constraints
- **No Gradients:** Zero gradient styling anywhere (solid backgrounds, solid text, solid borders).
- **No Emojis:** Zero emojis as UI icons or bullets (SVG Lucide icons only).
- **Motion:** Scroll reveal animation + click interactive feedback on all buttons/cards/links.
- **Typography:** IBM Plex Sans (`--font-sans`) and JetBrains Mono (`--font-mono`).
- **Colors:** Deep OLED background `#0F172A`, foreground `#F8FAFC`, accent `#22C55E`.

## Review Focus
1. **Gradient removal:** Verify no `.text-gradient` or radial gradient overlays remain in CSS or components.
2. **Click motion:** Verify all interactive buttons and cards have active click/tap state feedback (`active:scale-[0.98]` or similar).
3. **Scroll motion:** Verify `[data-reveal]` works smoothly across sections.
4. **Typography & Icons:** Verify IBM Plex Sans and JetBrains Mono fonts load correctly and Lucide icons render without emojis.
5. **Accessibility:** Verify high contrast, visible focus rings, and touch targets >= 44px.

---

### Task 1: Update Typography and CSS Tokens (Remove Gradients)

**Files:**
- Modify: `index.html`
- Modify: `src/index.css`

**Interfaces:**
- Consumes: Google Fonts for IBM Plex Sans & JetBrains Mono.
- Produces: Updated CSS theme variables and base styles with zero gradients.

- [ ] **Step 1: Update fonts in `index.html`**
Replace Plus Jakarta Sans link with IBM Plex Sans (`wght@300;400;500;600;700`) and JetBrains Mono (`wght@400;500;600;700`).

- [ ] **Step 2: Update `src/index.css`**
Remove `.text-gradient` and radial gradient classes. Update `@theme` fonts to IBM Plex Sans and JetBrains Mono. Ensure solid background and solid accents (`#22C55E`).

- [ ] **Step 3: Add click motion and active states in `src/index.css`**
Add universal interactive active feedback classes (e.g. `transition-transform duration-150 active:scale-[0.98]` or similar utility).

- [ ] **Step 4: Verify build succeeds**
Run: `npm run build`
Expected: PASS with no compilation errors.

- [ ] **Step 5: Commit**
```bash
git add index.html src/index.css
git commit -m "style: update typography, remove gradients, add click motion tokens"
```

---

### Task 2: Refine App Layout and Background (Solid Colors & Scroll Motion)

**Files:**
- Modify: `src/App.tsx`

**Interfaces:**
- Consumes: Solid background styles from `src/index.css`.
- Produces: Clean background without radial glow gradients.

- [ ] **Step 1: Remove radial gradient overlay in `src/App.tsx`**
Remove lines 21-24 (`bg-[radial-gradient...]`) in `src/App.tsx` so background is 100% solid OLED `#0F172A` with grid lines.

- [ ] **Step 2: Test build**
Run: `npm run build`
Expected: PASS.

- [ ] **Step 3: Commit**
```bash
git add src/App.tsx
git commit -m "refactor: remove gradient overlay from App layout"
```

---

### Task 3: Enhance Component Click & Scroll Motion

**Files:**
- Modify: `src/components/Navbar.tsx`
- Modify: `src/components/Hero.tsx`
- Modify: `src/components/Projects.tsx`
- Modify: `src/components/Contact.tsx`

**Interfaces:**
- Consumes: Click and scroll motion classes.
- Produces: Interactive click feedback and scroll reveal on all major elements.

- [ ] **Step 1: Add click feedback (`active:scale-[0.98] transition-all`) to buttons and cards across components**
Ensure all interactive elements provide tactile click feedback.

- [ ] **Step 2: Verify all components use Lucide icons with no emojis**
Check component imports and markup.

- [ ] **Step 3: Run full build and test**
Run: `npm run build`
Expected: PASS.

- [ ] **Step 4: Commit**
```bash
git add src/components/
git commit -m "feat: add click and scroll motion, ensure zero gradients and zero emojis"
```
