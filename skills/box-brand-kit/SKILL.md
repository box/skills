---
name: box-brand-kit
description: Box brand tokens, type, layout patterns and voice for anything rendered for a Box workflow (pages, dashboards, briefs, tables, charts, documents). Load this BEFORE writing any markup or user-facing copy for a Box skill so every surface looks and sounds like Box. Also use on "Box branding", "Box colours", "make it look like Box", "Box style".
---
<!-- shared-rules:skip -->

# Box brand kit

Clean, direct and calm: lots of white space, Box Blue for what matters, Navy for weight, and one warm highlight per view. Tokens come from Box FY26 brand and typeface guidance. Values marked *proposed* (accents, status colours, dark theme) are awaiting Box brand review, so use them exactly and don't substitute your own.

## Palette

| Token | Light | Dark | Use |
|---|---|---|---|
| `--brand-primary` | `#0061D5` (Box Blue) | `#0061D5` | Buttons, lead chart series |
| `--brand-figure` | `#0061D5` (Box Blue) | `#7FB1EC` | Key figures and stat-tile numbers (text) |
| `--brand-dark` | `#003C84` (Navy) | `#0B1319` | Hero band, footers |
| `--brand-surface` | `#FFFFFF` | `#151F26` | Page background |
| `--brand-surface-alt` | `#F4F7FB` | `#1E2B35` | Tiles, table stripes, chips |
| `--brand-ink` | `#151F26` (Gray Dark) | `#F2F5F8` | Body text |
| `--brand-muted` | `#4E4E4E` (Gray 80) | `#A9B4BF` | Labels, captions, axes |
| `--brand-link` | `#0061D5` | `#7FB1EC` | Links |
| `--brand-accent` | `#F5B31B` *(proposed)* | same | One highlight per view: border, marker, bar. **Never text.** |
| `--brand-border` | `#DCE3EC` | `#2E3D49` | Rules, tile borders |

Status (*proposed*, always with a text label, never colour alone): success `#1D7A4F` / `#5FD39B`, warning `#8A5A00` / `#F0C060`, danger `#B3261E` / `#F08A7C`.

Chart order: `#0061D5` → `#7F9DC1` (Navy 50) → `#6F4CBA` → `#7FB1EC` → `#26A269`; accent `#F5B31B` for the single highlighted point.

## CSS

Copy `references/tokens.css` into the page's `<style>`. It defines every token on `:root`, redefines them for dark mode (system preference plus `data-theme`), and gives `body` an explicit background. Use `var(--brand-…)` everywhere; no raw hex in components.

## Logo

No approved logo asset for generated pages. Set the wordmark as lowercase text **box**, weight 700, in `--brand-on-dark` on the hero band. Don't draw, trace or hotlink the Box logo.

## Type and shape

- Font: `"Inter Display", Inter, "Segoe UI", -apple-system, system-ui, sans-serif`. Headlines bold, body regular; line height 1.2 for headings, 1.4–1.5 for body. Never letter-space text to make it fit.
- Sentence case for every heading and button.
- Radius 8px; 1px borders, not shadows; 16px side gutter at phone width; generous spacing between sections.
- **Page anatomy:** hero band (Navy: wordmark, title, whose view and "as of"), then 2–4 stat tiles (big number in `--brand-figure`, label in muted), then the main board or table, then the sources and the footer.
- Tables: muted 13px headers, 1px row rules, first column links to Box, status as chips.
- Long body copy on white can use Gray 70 `#767676`; never Blue 80 or Navy 50 text on white.

## Voice

Empathetic but not sentimental, direct but not blunt, open but not vague.

- Prefer "You have three contracts to review before Friday. The Acme MSA renews first." over "3 documents were identified as requiring user review (status: PENDING)."
- Write to "you", lead with the answer, use active voice and contractions, and keep sentences short.
- No hype or superlatives. Write "Box integrations", not "Box's integrations". The product category is "Intelligent Content Management" (never "Intelligent Content Cloud").
- Dates like "Fri, Oct 24"; relative where it helps ("in 12 days"). Currency with a symbol; add the ISO code when currencies mix. No emoji.

## Rules

1. The accent appears once per view.
2. Never put accent, Navy 50 or light-blue text on white.
3. Footer on every rendered page: "Generated from your Box content · as of <time>". Never present output as an official Box communication.
4. Every record links back to Box (`https://app.box.com/file/<id>`, `/folder/<id>`, `/hubs/<id>`).
5. Pages must work in light and dark and at 375px width.
6. Every control does something; no placeholder sections, no sample rows.
7. Mark the page private-until-shared when it shows classified or personal content.
