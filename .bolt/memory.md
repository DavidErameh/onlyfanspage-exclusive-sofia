# Project memory

## Product intent & audience

- Single-page creator subscription page (OnlyFans-style), imported from GitHub repo `DavidErameh/onlyfanspage-exclusive`. Audience is content-creator monetization.
- Persona is fully established as "Sofia Amelia".

## Brand personality & voice

- Promotional, exclusive creator-brand tone; bio: "Here is my exclusive side".

## Visual design & UX direction

- Stack: Vite + React + TypeScript + Tailwind CSS, single-page app.
- Central config file drives page content/styling (name, joined date, bio, avatar, cover, links, pricing).
- User-provided photo of Sofia Amelia is now applied everywhere: avatar, cover image, age-confirmation ("I am older than 18") popup, post headers, and browser tab title. No placeholder imagery remains.
- All former "Mara" references (popup text, subscription copy, links, footer label) were replaced with Sofia Amelia branding; page is name-consistent throughout.

## Decisions, constraints & rationale

- Code imported via connected GitHub OAuth account (**DavidErameh**); type check and build pass cleanly.
- Project wired to use Supabase for backend — credentials/config must never be stored in this memory.
- Placeholder-portrait approach is retired; the real photo is the single source for all identity surfaces.

## Open questions & assumptions

- What comes next: design tweaks, new features, or Supabase integration?
- Which Supabase tables/features the page depends on is unknown until inspected.
- Payment/paid-link provider setup may need configuration (secrets stay out of this memory).