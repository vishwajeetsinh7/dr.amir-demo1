# VITALIS — Healthcare Web Design System

> A design system for premium clinic, hospital & doctor websites.
> Blended from 5 reference directions: Medihealth (department page clarity),
> ApexCare (deep-green modern hospital aesthetic), Healthcare Landing (conversion-first
> hero + appointment flow), Medpro (minimal doctor-portfolio structure), and
> classic Hospital/Clinic landing patterns (trust signals + stats).
>
> Use this file as the single source of truth when generating any healthcare
> client website. Every color, font, radius and component below is intentional.

---

## 1. Design Philosophy

1. **Calm authority.** Healthcare buyers are anxious. The design must feel like a
   steady hand: generous whitespace, muted depth, no visual noise.
2. **One green, used with conviction.** Deep evergreen is the brand anchor —
   dark sections feel institutional and trustworthy, light mint sections feel
   clinical and clean. Never introduce a second brand hue.
3. **Conversion is a design element.** The appointment CTA is treated like a
   component, not a button — it appears in the nav, hero, floating bar and footer.
4. **Photography over illustration.** Real doctors, real facility shots, warm
   natural light. Illustration only for empty states.
5. **Spend boldness once.** The signature element is the *split hero with the
   citrus appointment capsule* (see §6.2). Everything else stays quiet.

---

## 2. Color Tokens

### Core palette

| Token | Hex | Usage |
|---|---|---|
| `--evergreen-900` | `#0B2E26` | Dark hero sections, footer, nav-on-dark |
| `--evergreen-700` | `#134E3F` | Primary buttons, active states, icons |
| `--evergreen-500` | `#1F7A5F` | Links, hover states, secondary icons |
| `--mint-100` | `#E9F4EE` | Section backgrounds (alternating), card fills on white |
| `--mint-50` | `#F5FAF7` | Page background (never pure white pages) |
| `--citrus-400` | `#D4E86B` | **Accent — CTAs & highlights ONLY.** Max 2 uses per viewport |
| `--ink-900` | `#101816` | Headings on light |
| `--ink-600` | `#44524D` | Body text on light |
| `--ink-300` | `#8FA09A` | Captions, placeholders, dividers |
| `--paper` | `#FFFFFF` | Cards, modals, input fields |

### Semantic

| Token | Hex | Usage |
|---|---|---|
| `--success` | `#1F7A5F` | Confirmation (reuses evergreen-500 — no new greens) |
| `--warning` | `#C98A2D` | Non-critical alerts |
| `--danger` | `#B5493F` | Errors, emergency banner. Muted, never pure red |
| `--info` | `#3A6B8A` | Informational chips |

### Rules

- Dark sections (`--evergreen-900`) get `--mint-100` text, never pure white
  (softens contrast glare, keeps the clinical calm).
- `--citrus-400` sits ONLY on `--evergreen-900` or `--evergreen-700`
  backgrounds. Never citrus on white — it reads cheap.
- Alternate section backgrounds: `mint-50 → paper → mint-100 → evergreen-900`
  rhythm down the page. Never two dark sections adjacent.

```css
:root {
  --evergreen-900:#0B2E26; --evergreen-700:#134E3F; --evergreen-500:#1F7A5F;
  --mint-100:#E9F4EE; --mint-50:#F5FAF7; --citrus-400:#D4E86B;
  --ink-900:#101816; --ink-600:#44524D; --ink-300:#8FA09A; --paper:#FFFFFF;
  --success:#1F7A5F; --warning:#C98A2D; --danger:#B5493F; --info:#3A6B8A;
}
```

---

## 3. Typography

| Role | Face | Weights | Notes |
|---|---|---|---|
| Display | **Bricolage Grotesque** | 600, 700 | Headlines, section titles. Characterful without being playful |
| Body | **Figtree** | 400, 500, 600 | Paragraphs, UI, buttons |
| Data / eyebrow | **IBM Plex Mono** | 500 | Stats, timings, dept codes, eyebrows. Sparingly |

```css
--font-display:'Bricolage Grotesque', sans-serif;
--font-body:'Figtree', sans-serif;
--font-mono:'IBM Plex Mono', monospace;
```

### Type scale (desktop / mobile)

| Token | Size | Line-height | Face & weight |
|---|---|---|---|
| `display-xl` | 64 / 40px | 1.05 | Display 700, tracking -0.02em |
| `display-lg` | 44 / 32px | 1.1 | Display 700 |
| `heading-md` | 30 / 24px | 1.2 | Display 600 |
| `heading-sm` | 22 / 19px | 1.3 | Display 600 |
| `body-lg` | 18 / 17px | 1.6 | Body 400 |
| `body-md` | 16 / 15px | 1.6 | Body 400 |
| `label` | 14px | 1.4 | Body 600, tracking +0.01em |
| `eyebrow` | 13px | 1.2 | Mono 500, UPPERCASE, tracking +0.12em, color `--evergreen-500` |
| `stat` | 48 / 36px | 1.0 | Mono 500 |

### Rules

- Eyebrow above every section heading, mono, evergreen: `// CARDIOLOGY`,
  `// OUR DOCTORS`. The `//` prefix is part of the system voice.
- Headlines: sentence case. Never all-caps headlines (all-caps is reserved
  for eyebrows only).
- One highlighted word per hero headline may be italic Display or wrapped in
  the citrus underline treatment (§6.2) — never both.
- Max line length for body copy: 65ch.

---

## 4. Spacing, Radius, Elevation

### Spacing scale (8px base)

`4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128`

- Section vertical padding: `96px` desktop, `64px` mobile.
- Card internal padding: `24–32px`.
- Grid: 12-col, `1200px` max-width, `24px` gutters. Mobile: 4-col, `16px`.

### Radius

| Token | Value | Usage |
|---|---|---|
| `--r-sm` | 8px | Inputs, chips, tags |
| `--r-md` | 16px | Cards, images |
| `--r-lg` | 24px | Hero images, feature panels |
| `--r-pill` | 999px | Buttons, the appointment capsule, avatar frames |

Buttons are ALWAYS pill-shaped. This is a system signature.

### Elevation (soft, green-tinted — never grey shadows)

```css
--shadow-sm: 0 2px 8px rgba(11,46,38,.06);
--shadow-md: 0 8px 24px rgba(11,46,38,.10);
--shadow-lg: 0 20px 48px rgba(11,46,38,.14);
```

Cards on `mint` backgrounds use `--shadow-sm` + `1px solid rgba(19,78,63,.08)`
border. Reserve `--shadow-lg` for the floating appointment bar and modals.

---

## 5. Buttons & Inputs

### Primary — "Book appointment"
- Fill `--evergreen-700`, text `--mint-100`, pill, `16px 28px` padding.
- On dark sections: fill `--citrus-400`, text `--evergreen-900`.
- Hover: darken 8%, translateY(-1px), 160ms ease-out.
- Always paired with a calendar or arrow icon, icon after text.

### Secondary
- 1.5px `--evergreen-700` outline, transparent fill, evergreen text.
- On dark: outline `--mint-100`.

### Tertiary / link
- Evergreen text + underline offset 4px. Arrow `→` appears on hover, slides in 4px.

### Inputs
- `--paper` fill, `--r-sm`, 1px `rgba(19,78,63,.15)` border, `14px 16px` padding.
- Focus: 2px `--evergreen-500` ring. Labels above (never placeholder-as-label).
- Phone-first forms: in India, phone number field before email. WhatsApp
  opt-in checkbox pre-checked.

---

## 6. Signature Components

### 6.1 Navigation
- Sticky, `--paper` at 92% opacity + blur(12px), 72px tall.
- Left: logo. Center: 5 links max (Home · Departments · Doctors · About · Contact).
- Right: phone number in mono (`+91 …`) + primary pill CTA.
- Above nav on first load: a slim `--evergreen-900` utility bar with timings +
  emergency number in mono, dismissible.

### 6.2 Hero — the signature (split + citrus capsule)
```
┌───────────────────────────────────────────────┐
│ // TRUSTED CARE SINCE 1998                    │
│ Compassionate care,          ┌─────────────┐  │
│ close to home.               │  facility / │  │
│ [body-lg supporting line]    │  doctor     │  │
│ (Book appointment) (Call)    │  photo r-lg │  │
│                              └─────────────┘  │
│ ╔═══════════════════════════════════════════╗ │
│ ║ CITRUS CAPSULE: Dept ▾ | Doctor ▾ | Date | ║ │
│ ║                     (Find availability →)  ║ │
│ ╚═══════════════════════════════════════════╝ │
└───────────────────────────────────────────────┘
```
- The **appointment capsule**: pill-shaped bar, `--citrus-400` fill,
  `--evergreen-900` text, `--shadow-lg`, overlapping the hero's bottom edge by
  50%. This is the ONE bold element of the page.
- Hero background: `--mint-50` with an oversized, 4%-opacity medical cross or
  heartbeat line as a background mark, bottom-right.
- Photo treatment: `--r-lg`, one corner (top-right) radius exaggerated to 80px
  — recurs on all feature images site-wide.

### 6.3 Department cards (Medihealth-style clarity)
- Grid 3-up (desktop) / 1-up (mobile). `--paper` fill, `--r-md`.
- Structure: mono dept code eyebrow (`// 04 — ORTHOPEDICS`) → icon in a
  `--mint-100` pill → `heading-sm` → 2-line description → tertiary link
  "See department →".
- Hover: border turns `--evergreen-500`, icon pill turns `--evergreen-700`
  with mint icon. No lift/scale on cards (calm > flashy).

### 6.4 Doctor cards (Medpro-style)
- Portrait photo `--r-md` with the exaggerated-corner treatment, 4:5 ratio.
- Below: name (`heading-sm`) → specialty (label, `--evergreen-500`) →
  mono line: `MBBS, MD · 12 yrs exp` → pill outline button "Book with Dr. X".
- Photos: consistent background across all doctors (shoot against
  `--mint-100` or edit to match).

### 6.5 Stats band
- `--evergreen-900` full-width. 3–4 stats in mono `stat` size, `--citrus-400`
  numerals, `--mint-100` labels beneath.
- Numbers count up on scroll-into-view once (respect reduced-motion).

### 6.6 Trust strip
- Directly under hero: logos/badges row (NABH, ISO, insurance partners,
  "10k+ patients") in `--ink-300` monochrome, 60% opacity.

### 6.7 Testimonials
- One large quote at a time (carousel), `display-lg` at 32px, Display 600,
  `--ink-900`, patient name + treatment in mono beneath. No star ratings
  visuals — the words carry it. Quote mark rendered in `--citrus-400` only
  when the section sits on dark.

### 6.8 Floating action (mobile)
- Bottom-fixed bar, `--paper`, `--shadow-lg`: half "Call now" (outline) /
  half "WhatsApp" (evergreen fill, WhatsApp glyph). Appears after 60% scroll.

### 6.9 Footer
- `--evergreen-900`. 4 columns: About+logo · Departments · Quick links ·
  Contact (mono for phone/timings). Bottom row: map embed thumbnail `--r-md`.
- Emergency number repeated here, large, mono.

---

## 7. Imagery Rules

- Warm-graded photography: lift shadows toward green, never blue-cold clinical.
- Doctors: genuine smiles, eye contact, shot at eye level (not stock-looking
  low angles). Facility: wide, daylight, decluttered.
- Every feature image gets the exaggerated top-right corner (80px) — this is
  a system-wide fingerprint.
- Image overlays on dark sections: `linear-gradient(rgba(11,46,38,.55), rgba(11,46,38,.85))`.
- No generic stethoscope-on-desk stock. If no client photos exist, use
  abstract mint gradients + iconography instead.

---

## 8. Motion

| Moment | Behavior |
|---|---|
| Page load | Hero text lines rise 16px + fade, 80ms stagger; capsule fades up last |
| Scroll reveals | Sections fade + rise 24px, once, `cubic-bezier(.22,.61,.36,1)`, 480ms |
| Stat band | Count-up, 1.2s, once |
| Buttons | 160ms color + 1px lift |
| Cards | Border-color transition only, 200ms |

- `prefers-reduced-motion`: all reveals become instant, count-ups render final values.
- Never: parallax, cursor-followers, marquees, auto-playing video with sound.

---

## 9. Accessibility & Quality Floor

- Contrast: all text ≥ 4.5:1 (`--ink-600` on `--mint-100` passes; citrus is
  never used for text on light).
- Focus: 2px `--evergreen-500` ring, 2px offset, on every interactive element.
- Touch targets ≥ 44px. Font-size floor 15px on mobile.
- Emergency phone number reachable within one interaction from any viewport.
- Forms: labeled, error text in `--danger` with icon + fix instruction
  ("Enter a 10-digit mobile number"), never just red borders.
- Semantic landmarks: `header / nav / main / section[aria-label] / footer`.

---

## 10. Page Recipes

**Home:** Utility bar → Nav → Hero + capsule → Trust strip → Departments (6)
→ Why-us split (photo + 4 checkmarks) → Stats band (dark) → Doctors (4) →
Testimonial → FAQ accordion → CTA band (dark, citrus button) → Footer.

**Department page (Medihealth pattern):** Mini-hero (mint, dept eyebrow +
name + book CTA) → Overview + conditions treated (2-col) → Procedures cards →
Dept doctors → Insurance/pricing note → FAQ → CTA band.

**Doctor profile (Medpro pattern):** Split hero (photo left, credentials
mono-stacked right + book capsule) → About → Expertise chips → Timings table
(mono) → Testimonials → CTA.

---

## 11. Theming — 3 Switchable Color Themes

The system ships with three complete themes. Only the color layer changes —
typography, spacing, radius, components and motion are identical across all
three. This lets you re-skin the same build per client in minutes.

Themes are applied via a `data-theme` attribute on `<html>`:

```html
<html data-theme="evergreen">   <!-- default -->
<html data-theme="ocean">
<html data-theme="dusk">
```

### Theme A — `evergreen` (default)
The core VITALIS palette from §2. Best for: multi-specialty clinics,
general hospitals, physiotherapy, dental.

### Theme B — `ocean` (calm teal-blue)
For clients who insist on "medical blue" — this is the elevated version:
deep teal-navy instead of generic #0066FF healthcare blue.
Best for: diagnostics labs, eye care, pediatrics.

| Token | Hex |
|---|---|
| `--brand-900` | `#0A2A3D` (deep sea) |
| `--brand-700` | `#0F4C6B` |
| `--brand-500` | `#2178A0` |
| `--tint-100` | `#E7F1F6` |
| `--tint-50` | `#F4F9FB` |
| `--accent-400` | `#7FE0D3` (aqua mint — CTAs on dark only) |

### Theme C — `dusk` (warm plum)
Warm, premium, feminine-leaning without being pink.
Best for: dermatology, maternity & gynae clinics, aesthetic/cosmetic centers,
bridal makeup studios (reusable outside healthcare).

| Token | Hex |
|---|---|
| `--brand-900` | `#33202E` (deep plum) |
| `--brand-700` | `#5C3A52` |
| `--brand-500` | `#8A5B7B` |
| `--tint-100` | `#F5ECF1` |
| `--tint-50` | `#FBF7F9` |
| `--accent-400` | `#F2C879` (soft gold — CTAs on dark only) |

### Implementation — semantic token remap

Components must reference ONLY the semantic tokens below, never raw palette
hexes. The theme attribute remaps them:

```css
/* ---- Theme A: Evergreen (default) ---- */
:root, [data-theme="evergreen"] {
  --brand-900:#0B2E26; --brand-700:#134E3F; --brand-500:#1F7A5F;
  --tint-100:#E9F4EE;  --tint-50:#F5FAF7;   --accent-400:#D4E86B;
}
/* ---- Theme B: Ocean ---- */
[data-theme="ocean"] {
  --brand-900:#0A2A3D; --brand-700:#0F4C6B; --brand-500:#2178A0;
  --tint-100:#E7F1F6;  --tint-50:#F4F9FB;   --accent-400:#7FE0D3;
}
/* ---- Theme C: Dusk ---- */
[data-theme="dusk"] {
  --brand-900:#33202E; --brand-700:#5C3A52; --brand-500:#8A5B7B;
  --tint-100:#F5ECF1;  --tint-50:#FBF7F9;   --accent-400:#F2C879;
}
/* Shared inks & semantics stay constant across themes */
:root {
  --ink-900:#101816; --ink-600:#44524D; --ink-300:#8FA09A; --paper:#FFFFFF;
  --shadow-tint: var(--brand-900);
}
```

Migration note: everywhere §2–§10 says `--evergreen-*`, `--mint-*` or
`--citrus-400`, read it as `--brand-*`, `--tint-*` and `--accent-400`.
Shadows derive their tint from `--brand-900` so elevation recolors itself
automatically per theme.

### Theme switcher component

- Placement: footer utility row (client-facing sites), or floating bottom-left
  pill during demos/pitches so the client can flip themes live.
- Anatomy: pill container (`--paper`, `--shadow-md`, `--r-pill`) holding three
  20px circular swatches (each theme's `--brand-700` with a 3px `--tint-100`
  inner ring). Active swatch: 2px `--brand-500` outer ring + ✓ glyph.
- Interaction: click sets `data-theme` on `<html>`, persists to
  `localStorage('vitalis-theme')`, read back on load before first paint
  (inline script in `<head>` to prevent flash of wrong theme).
- Transition: `html { transition: background-color .3s } ` plus
  `* { transition: background-color .3s, border-color .3s, color .3s }`
  applied ONLY for 400ms after a switch (add/remove a `.theming` class) —
  permanent global transitions hurt performance.
- Accessibility: swatches are `<button>`s with `aria-label="Switch to Ocean
  theme"`, `aria-pressed` state, visible focus ring, 44px touch target
  (swatch sits inside a larger hit area).
- Sales tip: during a pitch, flipping the theme live in front of a client is
  a closer — "yeh wala aapke brand pe zyada suit karega" — let them pick.

---

## 12. Don'ts

- ❌ Pure white page backgrounds (always `--mint-50`)
- ❌ Citrus on light backgrounds, or more than 2 citrus elements per viewport
- ❌ Blue anywhere (the default healthcare cliché this system exists to avoid)
- ❌ Grey drop shadows, hard black text (`#000`)
- ❌ Icon-heavy feature grids with 8+ items
- ❌ Sliders/carousels for anything except testimonials
- ❌ All-caps headlines, letter-spaced body text
- ❌ Stocky "doctor pointing at floating UI" imagery
