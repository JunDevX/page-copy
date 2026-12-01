# Replicating a page from a reference URL

Use when the user gives a URL and says "copy", "make like this", or "same style".

## Workflow

1. **Fetch** the page (HTML, CSS, visible text). If you have a screenshot tool, take desktop (1440px) and mobile (390px) shots.
2. **Inventory** in a short list:
   - Sections in order (nav, hero, features, proof, pricing, FAQ, footer, etc.)
   - Content hierarchy of each section (what is the headline, subhead, CTA, supporting items)
   - Layout system: grid columns, max width, spacing rhythm, breakpoints
   - Type: families, scale, weights; color tokens; radius; shadows; motion
3. **Extract tokens** into CSS custom properties. Round colors to the actual hex values you can see in the source. Identify fonts from `font-family` and `@font-face`/Google Fonts links.
4. **Decide fidelity** by asking (only if unclear): exact clone of layout, or "same structure, new look". Default: same structure and content hierarchy, with the design rules from `SKILL.md` applied to anything the user did not ask to preserve (if the source uses purple or Inter and the user said "copy exactly", keep it; if they said "similar", replace them).
5. **Rebuild** semantically and cleanly: do not paste minified or framework-generated markup; write fresh, readable HTML/CSS. Remove tracking scripts, cookie banners, and third-party widgets unless asked.
6. **Verify** against the inventory: every section present, same order, same responsive behavior at 390px and 1440px, no broken assets.

## Rules

- Replace remote images you cannot legally reuse with placeholders (SVG shapes or neutral blocks with correct aspect ratio) and say so.
- Do not copy logos, trademarks, or long text verbatim for a different brand. Rewrite copy for the user's actual subject.
- Do not copy proprietary fonts that are not freely licensed; substitute the closest free font and name it.
- Keep a short `NOTES` comment at the top of the HTML: source URL, what was preserved, what was changed.

## Output for a replication task

1. Inventory (sections + tokens) in 10-15 lines.
2. Complete `index.html`.
3. A list of deliberate deviations from the source and why.
