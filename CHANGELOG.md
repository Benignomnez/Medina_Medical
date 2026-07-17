# Changelog — Beauty at Davina / Davina Medical Care redesign

Tracks how the concept evolved and why, against the signed *Contrato de
Prestación de Servicios de Desarrollo Web y Gestión de Proyecto* (Katherine
Gonzalez Taveras / Benigno Martinez Garcia, 16 jul 2026, proyecto "Beauty at
Davina").

## v1 — `2026-07-02-vista-conceptual-homepage.html`
Initial pitch mockup, built before we had access to the real site. Speculative
navy/emerald/gold palette, invented copy. Superseded once real screenshots
came in — kept for history only, not a design reference anymore.

## v2 — `2026-07-02-vista-conceptual-homepage-v2-real-brand.html`
Rebuilt from actual `davinamedical.com` screenshots.
- Replaced invented palette with the real brand: maroon `#7B1F2A` / cream
  `#F6F1E3` / ink `#262220`, plus a new sage `#3F6355` accent reserved for
  Beauty at Davina to visually separate the two brands (their site currently
  doesn't).
- Kept real copy verbatim: hero headline, "Contact Us" CTA, footer contact
  info, and all three patient reviews word-for-word.
- Fixed a copy typo on their live site ("Let Us Take *Of* You" → "Let Us Take
  *Care* Of You").
- Rebuilt "Trusted By" as unified text badges (their live version mixes
  inconsistent logo art/colors).
- Added a before/after comparison strip (mini "today" vs "proposed" browser
  frames) as the opening pitch device.
- Scope at this point: **one homepage**, no subpages.

## v3 — `davina-concept-v3-glass.html` (current)
Triggered by reading the signed contract in full. Two kinds of changes:

### A. Visual — contract-mandated glassmorphism
Clause **SEGUNDA** requires *"una interfaz de usuario avanzada (incluyendo
efectos visuales como glassmorphism y microinteracciones fluidas)"*. v2 was
flat/editorial cards; v3 reskins every panel (nav, hero, service cards,
review cards, doctor bio, footer, plan chips) as frosted glass — blurred
translucent surfaces over a soft animated maroon/sage mesh background —
while keeping the same real brand colors and copy from v2 unchanged.
Added: shimmer sweep on primary buttons, card hover-lift with shadow bloom,
ambient drifting mesh gradient (all disabled under `prefers-reduced-motion`).

### B. Content — new section stubbed for a contract-required module
Added an **"Antes y Después"** section with a *working* drag-to-compare
slider (keyboard-accessible via a native range input). It uses placeholder
gradient panels, not real photos — see Open Items below — but proves out the
interaction pattern the contract's Section 7 (Clause SEGUNDA, item 7)
requires, and names exactly what's blocking it going live with real photos.

### Not yet built (flagged, not silently dropped)
The contract specifies an **8-page site**; v1–v3 are still only the **Home**
page treated as a single scrollable mockup. Not yet started, pending assets:
- Individual treatment subpages (Inyectables: Botox/Rellenos/Labios/PRP;
  Bienestar: Terapia IV/Pérdida de Peso; Cuidado Especializado)
- **Equipo** (Team) — only Dr. Luisa is featured; NP + 2 medical assistants
  need photos/bios
- **Galería** — needs real facility/patient-experience photography
- **Contacto** page — real validated form with anti-spam + no-PHI handling
  (currently just `mailto:`/`tel:` links)
- Live **appointment booking** integration (currently a static CTA button —
  see the vendor brief for why this depends on a platform decision)
- Local SEO pages targeted at the contract's named areas (Homestead, Cutler
  Bay, West Kendall specifically, per Clause SEGUNDA)

## Open items blocking full build-out
1. **Domain decision** — new domain vs. subdomain vs. path (see brief to
   Katherine)
2. **Booking platform decision** — client has none today; Hito 2 depends on
   picking one
3. **Signed patient consent/releases** for any before/after photos or named
   testimonials used in marketing
4. **Real photography and copy** for Galería, Equipo, and treatment subpages
5. **Budget/timeline gut-check** — $1,020 net / 3–4 weeks for the full 8-page
   + booking + before-after scope is tight; recommend proposing a phased
   delivery (Home/About/Services/Contact/Team first, subpages+Gallery+Before-
   After as phase 2) to Katherine before Hito 1 kicks off.
