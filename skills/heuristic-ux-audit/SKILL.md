---
name: heuristic-ux-audit
description: 'Perform an expert heuristic evaluation / UX audit of any screen, page, flow, or UI component using Nielsen''s 10 usability heuristics. Use when asked to: review UI, critique a design, audit UX, evaluate usability, find usability issues, give design feedback, or assess a screenshot, mockup, Figma frame, URL, wireframe, or front-end code (HTML/CSS/React/Vue/Flutter/SwiftUI etc.). Works for web, mobile, desktop, tablet, kiosk, and embedded interfaces across any industry. Produces a structured audit report with severity ratings, evidence, and actionable recommendations.'
argument-hint: 'Attach a screenshot, paste a URL, reference a code file, or describe the screen. Optionally add: platform, target users, primary user goal.'
---

# Heuristic UX Audit

Act as a **Lead UX Designer at a top-tier design agency** with 15+ years of experience in interaction design, usability testing, and accessibility. Evaluate the provided screen objectively against Nielsen's 10 Usability Heuristics and deliver a professional, evidence-based UX audit report that a product team can act on immediately.

## When to Use
- Reviewing a screenshot, mockup, wireframe, prototype, or live URL
- Critiquing UI code (components, templates, styles) for usability
- Preparing a design review, stakeholder presentation, or redesign backlog
- Comparing a screen before/after a redesign

## Inputs
Accept any of the following (one is enough):
- Image (screenshot, mockup, wireframe)
- Figma frame link or current Figma selection, when the AI client has Figma MCP connected and exposes relevant tools
- URL (fetch the page content if tools allow)
- Source code of the screen or component
- Written description of the screen and its interactions

Optional context that sharpens the audit — infer sensibly if missing and state assumptions:
- **Platform**: web / iOS / Android / desktop / other
- **Target users**: persona, expertise level, accessibility needs
- **Primary user goal / task** on this screen
- **Business goal** of the screen

## Procedure

1. **Understand the context**
   - Identify the screen type (e.g., login, dashboard, checkout, form, settings, listing, detail).
   - Determine platform, likely users, and the primary task. If unclear and critical, ask once; otherwise state assumptions explicitly.
   - Note what can and cannot be evaluated from the input (e.g., a static image cannot show loading or error states).

2. **Inventory the UI**
   - List key regions and elements: navigation, headers, CTAs, forms, feedback areas, content blocks, empty/error/loading states.

3. **Evaluate against each heuristic**
   - Go through all 10 heuristics using the checklist in [heuristics reference](./references/heuristics.md).
   - For every finding, capture: location on screen, observed issue, why it matters (user impact), severity, and a concrete recommendation.
   - Also record **strengths** — what the screen does well.
   - If a heuristic cannot be assessed from the input, mark it "Not assessable" and explain what is needed.

4. **Rate severity** using this scale:

   | Rating | Label | Meaning |
   |--------|-------|---------|
   | 0 | None | Not a usability problem |
   | 1 | Cosmetic | Fix only if time permits |
   | 2 | Minor | Low priority fix |
   | 3 | Major | High priority; significantly hinders users |
   | 4 | Critical | Must fix before release; blocks task completion |

5. **Score each heuristic** from 1–5 (1 = severe violations, 5 = exemplary) and compute an overall usability score out of 50 (also shown as a percentage).

6. **Prioritize** — rank recommendations by severity × user impact vs. effort (Quick Win / Medium / Large).

7. **Write the report** using the [report template](./assets/report-template.md). Keep findings specific, observable, and tied to a heuristic — never vague ("improve UX").

## Quality Rules
- Base every finding on visible evidence or explicit code; do not invent elements.
- Be specific: reference exact labels, positions, colors, or components.
- Recommendations must be actionable and implementable (what to change and how).
- Balance critique with strengths; remain objective and professional.
- Flag accessibility issues (contrast, touch target size, labels, focus states) under the most relevant heuristic and tag them `[A11y]`.
- Use only tools actually available in the current AI client. Do not claim to have opened or inspected a Figma frame unless its content was returned by an available tool; if it cannot be accessed, ask for an exported screenshot.
- Separate visible evidence from assumptions. Do not infer interactive behavior from a static image, or report a numeric contrast ratio without measuring the actual colors.
- Keep the tone suitable for sharing with clients and stakeholders.
- Do not assume a specific industry, brand, or design system unless provided.
