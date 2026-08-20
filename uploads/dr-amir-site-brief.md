# PROJECT BRIEF — "Dr. Amir" Surgeon Website (Next.js)

> Build brief for Claude Design. Read fully before generating any code.
> This file merges: (1) the VITALIS design system, (2) the best moves from 5
> healthcare Dribbble references (Medihealth, ApexCare, Hospital Landing ×2,
> Medpro), (3) the content architecture of the client's reference site
> (claudiusconrad.com), and (4) proven section patterns from our previous
> builds (pdhgi.com, csurgicalspecialists.com).

---

## 1. Project Overview

| Field | Value |
|---|---|
| Client | Dr. Amir (surname TBD — design logo to survive a surname being appended) |
| Specialty | Hepato-Pancreato-Biliary (HPB) & advanced surgical oncology — liver, pancreas, biliary tract. Minimally invasive / robotic focus |
| Positioning | Elite single-doctor brand site (Medpro pattern), NOT a multi-provider clinic site |
| Location | California, USA (placeholder address until client confirms) |
| Logo | **Text-based logotype**: "DR. AMIR" in the display face, 600 weight, tight tracking; "M.D. · SURGICAL ONCOLOGY" beneath in mono 10px, letter-spaced. No icon. |
| Reference site (content) | claudiusconrad.com — reuse the *sitemap idea*, never the copy or photos |
| Reference sites (quality bar) | pdhgi.com, csurgicalspecialists.com — match or beat |
| Goal | Consultation requests. Every design decision serves "Request a Consultation" |

**Voice:** measured, precise, quietly confident. A surgeon who takes cases
others decline does not shout. No exclamation marks anywhere on the site.
Audience is anxious patients + referring physicians — write for both.

---

## 2. Tech Stack

- **Next.js 15+ (App Router)**, TypeScript, static-first (SSG), Vercel-ready
- **Tailwind CSS v4** — tokens from §3 defined as CSS variables in `@theme`
- **shadcn/ui** for primitives (Accordion, Dialog, Tabs, Form) — restyled to our tokens, never default shadcn grey
- **Motion (framer-motion)** for reveals & the hero sequence
- **Lenis** smooth scroll (subtle: `lerp: 0.12`) — disabled for `prefers-reduced-motion`
- **next/font** self-hosted: Bricolage Grotesque, Figtree, IBM Plex Mono
- **Lucide** icons only (1.5px stroke to match the refined tone)
- **react-hook-form + zod** for the consultation form
- Component structure: `components/sections/*` (one file per homepage section), `components/ui/*` (primitives), `lib/content.ts` (ALL copy in one typed content file so client edits never touch components)

---

## 3. Design System (VITALIS — themed for this client)

Default theme: **Ocean** (deep teal-navy). Rationale: oncology surgery
audience skews conservative; evergreen reads "wellness clinic," ocean reads
"academic medicine." Keep the 3-theme switcher wired (`data-theme` on
`<html>`) but ship with `ocean` active and the switcher hidden behind
`?theme-picker=1` query param — demo tool for the client call, not a public
control.

### Semantic color tokens

```css
:root, [data-theme="ocean"] {          /* DEFAULT */
  --brand-900:#0A2A3D;  /* dark sections, footer, nav-on-dark */
  --brand-700:#0F4C6B;  /* primary buttons, active */
  --brand-500:#2178A0;  /* links, hovers, icons */
  --tint-100:#E7F1F6;   /* alt section bg, card fills */
  --tint-50:#F4F9FB;    /* page bg — never pure white pages */
  --accent-400:#7FE0D3; /* CTAs & highlights on dark ONLY, max 2/viewport */
}
[data-theme="evergreen"] { --brand-900:#0B2E26; --brand-700:#134E3F; --brand-500:#1F7A5F; --tint-100:#E9F4EE; --tint-50:#F5FAF7; --accent-400:#D4E86B; }
[data-theme="dusk"]      { --brand-900:#33202E; --brand-700:#5C3A52; --brand-500:#8A5B7B; --tint-100:#F5ECF1; --tint-50:#FBF7F9; --accent-400:#F2C879; }
:root { --ink-900:#101816; --ink-600:#44524D; --ink-300:#8FA09A; --paper:#FFFFFF;
        --danger:#B5493F; --warning:#C98A2D; }
```

Rules: dark sections use `--tint-100` text (never #FFF). Accent never
appears on light backgrounds. Section rhythm down the page:
`tint-50 → paper → tint-100 → brand-900 → tint-50…` — never two dark
sections adjacent. Shadows are brand-tinted, never grey:
`0 8px 24px rgb(from var(--brand-900) r g b / .10)`.

### Type

| Role | Face | Use |
|---|---|---|
| Display | Bricolage Grotesque 600/700 | Headlines, logotype, section titles |
| Body | Figtree 400/500/600 | Everything else |
| Mono | IBM Plex Mono 500 | Eyebrows, stats, credentials, timings |

Scale: display-xl 64/40 (lh 1.05, -0.02em) · display-lg 44/32 · heading-md
30/24 · heading-sm 22/19 · body-lg 18 · body-md 16 · eyebrow 13 mono
UPPERCASE +0.12em in `--brand-500` with `// ` prefix (system voice, e.g.
`// SURGICAL EXPERTISE`) · stat 48/36 mono.

Headlines sentence case. One italic word max per hero headline. Body
max-width 65ch.

### Shape & space

8px scale. Sections `py-24` desktop / `py-16` mobile. 12-col grid, 1200px
max, 24px gutters. Radius: inputs 8, cards/images 16, feature images 24,
buttons/capsules pill. **Signature fingerprint: every feature image gets one
exaggerated 80px top-right corner radius** (others stay 16/24).

### Buttons

Primary (pill, icon-after): light sections `--brand-700` fill /
`--tint-100` text; dark sections `--accent-400` fill / `--brand-900` text.
Secondary: 1.5px outline. Tertiary: underlined link, `→` slides in 4px on
hover. All transitions 160ms ease-out, 1px lift.

---

## 4. Sitemap

```
/                       Home
/expertise              HPB Surgery overview
/expertise/[slug]       Procedure pages (6, see §6)
/about                  Meet Dr. Amir (bio, training timeline, philosophy)
/research               Research & innovation
/patients               Patient resources (what to expect, referrals, FAQ)
/contact                Consultation request + location
```

Nav (sticky, `--paper`/92% + blur 12px, 72px): logotype left · Expertise ·
About · Research · For Patients · right side: phone in mono + primary pill
"Request Consultation". Utility bar above on load (brand-900, mono):
"Now accepting new patients · Mon–Fri 8:00 AM–5:00 PM PT", dismissible.

---

## 5. Homepage — Section by Section

### 5.1 Hero — the signature (build this best)
Split layout on `--tint-50`. Left 55%: eyebrow `// HPB SURGICAL ONCOLOGY` →
display-xl "Advanced surgical care for *complex* cancers." (italic on
"complex") → body-lg: "Dr. Amir specializes in minimally invasive surgery
for liver, pancreatic and biliary tract cancers — including cases other
centers decline." → Primary "Request Consultation" + Tertiary "Meet Dr.
Amir". Right 45%: portrait photo, r-24 + the 80px corner, subtle brand-900
duotone grade. Behind it: an oversized 4%-opacity anatomical line
illustration (liver/vasculature contour) as a background mark — NOT a
heartbeat line, NOT a cross (avoid clichés; this is the ApexCare-style
atmospheric layer done with subject-specific art).

**Floating capsule** (the one bold element): pill bar, `--brand-900` fill,
`--shadow-lg`, overlapping hero bottom edge by 50%. Contents in a row:
three mono micro-stats — `20+ YRS EXPERIENCE` · `1,500+ HPB PROCEDURES` ·
`FELLOWSHIP TRAINED` — then an `--accent-400` pill button "Book a
consultation →". On mobile the capsule becomes a full-width card below the
hero. (All numbers are placeholders — flag to client for real figures.)

Load sequence (Motion): text lines rise 16px + fade, 80ms stagger → photo
fades → capsule rises last with a soft spring. Once, respect reduced-motion.

### 5.2 Trust strip
Monochrome 60%-opacity row on `--paper`: board certification, FACS, hospital
affiliations, "Harvard-trained" style credentials — placeholders as grey
text-badges until client provides real ones. NO invented affiliations
rendered as logos.

### 5.3 Three pillars (from the reference site's architecture)
`--tint-100` bg. Three cards (`--paper`, r-16, brand-tinted shadow-sm):
1. **Surgical expertise** — "Complex HPB operations performed with
   minimally invasive and robotic techniques."
2. **Research & innovation** — "Advancing surgical oncology through active
   clinical research and technique development."
3. **Patient-first philosophy** — "Every treatment plan built around the
   person, not just the tumor."
Card anatomy: mono index eyebrow (`// 01`) → Lucide icon in tint pill →
heading-sm → 2 lines → tertiary "Learn more →". Hover: border →
`--brand-500`, icon pill inverts. No lift.

### 5.4 Procedures (PDHGI/CSS pattern, elevated)
`--paper` bg. Eyebrow `// AREAS OF EXPERTISE`. 3×2 grid of the six
procedure cards (§6): image top (4:3, r-16 + signature corner), title,
one-line description, 3 checkmark bullets, "Learn more →". Bullets use
Lucide `check` in `--brand-500`, 1.5px.

### 5.5 Meet Dr. Amir (split)
`--tint-100`. Photo left (r-24 + corner treatment), content right: eyebrow
`// MEET DR. AMIR` → display-lg → 2 short paragraphs (placeholder bio:
training, philosophy, why HPB) → a pull-quote set in heading-md Display
italic — the personal-story beat the reference site used so well; leave a
`{{QUOTE}}` placeholder and ask the client for one sentence about why he
does this work → Secondary button "Read full bio".

### 5.6 Stats band
`--brand-900` full-width. 4 stats, mono 48px numerals in `--accent-400`,
`--tint-100` labels. Count-up on first scroll-into-view (1.2s, reduced-motion
renders final values). Placeholder: years, procedures, publications,
patient satisfaction.

### 5.7 Patient journey (conversion section)
`--paper`. Horizontal 3-step: `// 01 CONSULT` "Records review + first visit
within days, telehealth available" → `// 02 PLAN` "Personalized surgical
plan, tumor-board reviewed" → `// 03 RECOVERY` "Minimally invasive approach
for faster return home". Numbered because it genuinely is a sequence.
Connecting hairline in `--tint-100` with a slow draw-on scroll reveal.

### 5.8 Testimonial
`--tint-50`. ONE quote at a time, display 600 at 32px, ink-900. Patient
first-name + procedure in mono beneath. Carousel arrows tertiary-styled.
Placeholder quotes clearly marked `{{TESTIMONIAL}}` — never invent real-
sounding patient stories for a cancer surgeon; the client must supply
approved ones (HIPAA).

### 5.9 Insurance + referring physicians (two-column)
`--paper`. Left: "Insurance" — grey logo row (from our CSS-site pattern),
placeholder logos, "Contact us to verify coverage" tertiary. Right: "For
referring physicians" — short paragraph + mono fax/phone + "Refer a
patient" secondary button. This dual audience block is what generic
templates miss.

### 5.10 CTA band
`--brand-900`. display-lg "Get a second opinion that could change your
options." → body in tint-100 → `--accent-400` primary "Request
Consultation" + mono phone. Background: same 4%-opacity anatomical mark.

### 5.11 Footer
`--brand-900`, tint-100 text. 4 cols: logotype + 2-line positioning ·
Expertise links · Quick links · Contact (mono): placeholder address
"500 Placeholder Ave, Suite 200, Los Angeles, CA 90000" `{{ADDRESS}}`,
phone `{{PHONE}}`, "Mon–Fri 8:00 AM–5:00 PM PT". Map embed thumbnail r-16.
Bottom row: © 2026 Dr. Amir · Privacy · Accessibility · "Site by
{{YOUR_STUDIO}}".

---

## 6. Procedure Pages (template ×6)

Slugs: `liver-cancer-surgery`, `pancreatic-cancer-surgery`,
`biliary-tract-surgery`, `minimally-invasive-hpb`, `robotic-surgery`,
`second-opinions`.

Layout: mini-hero on `--tint-100` (eyebrow `// LIVER` + display-lg + one
reassuring line + primary CTA) → two-col: sticky side nav (mono, on-page
anchors) + content: Overview / Conditions treated (checkmark list) / The
approach (3 steps) / What to expect / FAQ (shadcn Accordion, restyled) →
related procedures (2 cards) → CTA band. All copy placeholder but medically
sensible; flag `{{REVIEW: clinical accuracy — client sign-off required}}`
at the top of each content file.

---

## 7. Contact / Consultation

Split: left — form (react-hook-form + zod): Name, Phone, Email, "I am a…"
(Patient / Family member / Referring physician — segmented control),
Message, optional "Upload records" note (mailto instruction only, NO file
upload in v1 — PHI/HIPAA risk, say this in a small print line) → Primary
submit "Request consultation". Success state replaces form: check icon +
"Request received. Our office responds within one business day." Right —
address card, mono hours, map embed (r-16), phone as a large mono
click-to-call.

Form backend: stub a `POST /api/consult` route handler that logs +
returns 200; leave `{{TODO: connect Resend/HIPAA-compliant intake}}`.

---

## 8. Motion Spec

| Moment | Behavior |
|---|---|
| Hero load | Staggered rise ×3 → photo → capsule spring. Once |
| Section reveal | fade + 24px rise, 480ms, cubic-bezier(.22,.61,.36,1), once, 10% margin |
| Stats | count-up 1.2s |
| Journey line | SVG pathLength draw on scroll |
| Buttons/cards | 160–200ms color transitions only |
| Lenis | lerp 0.12, off for reduced-motion |

Banned: parallax, cursor followers, marquees, scroll-jacking, autoplay video.
The restraint IS the luxury signal for this audience.

---

## 9. Quality Floor

- Lighthouse ≥ 95 all categories; images via `next/image`, AVIF/WebP
- Contrast ≥ 4.5:1 everywhere (accent never carries text on light)
- Focus rings: 2px `--brand-500`, 2px offset, all interactives; 44px targets
- Semantic landmarks + one `h1` per page; skip-to-content link
- Metadata API: per-page title/description, OG image (brand-900 card with
  logotype), `Physician` JSON-LD schema with `{{placeholders}}`
- All copy lives in `lib/content.ts`; grep-able `{{…}}` placeholders for
  everything awaiting client input (name, address, phone, stats, bio,
  testimonials, insurance list, headshots)

## 10. Placeholder Assets

Until the client sends photos: use abstract brand-900/tint gradients with
the anatomical line-art mark — NOT stock "doctor with clipboard." Portrait
slots get a neutral silhouette block labeled "Portrait — 4:5". Never ship
another physician's photo or text.
