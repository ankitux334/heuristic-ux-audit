# Nielsen's 10 Usability Heuristics — Evaluation Checklist

The heuristics were introduced by Jakob Nielsen. This checklist is a practical paraphrase for this skill; see [Nielsen Norman Group's overview](https://www.nngroup.com/articles/ten-usability-heuristics/) for the source.

Use these guiding questions to evaluate any screen. Not every question applies to every screen.

## H1: Visibility of System Status
The system should keep users informed about what is going on through timely, appropriate feedback.
- Is the current location clear (active nav state, page title, breadcrumbs, step indicator)?
- Are loading, saving, processing, and success states communicated?
- Do interactive elements show hover, focus, pressed, selected, and disabled states?
- Is progress shown for multi-step or long-running tasks?

## H2: Match Between the System and the Real World
Use users' language, concepts, and conventions rather than system-oriented terms.
- Is copy free of jargon, internal codes, and technical terms?
- Do icons, metaphors, and imagery match real-world meaning?
- Is information in a natural and logical order?
- Are formats (dates, currency, units) appropriate for the audience/locale?

## H3: User Control and Freedom
Users need a clearly marked "emergency exit" to leave unwanted actions.
- Are Undo, Cancel, Back, and Close readily available?
- Can users exit modals, flows, and overlays easily?
- Can users edit or reverse choices without starting over?

## H4: Consistency and Standards
Users should not wonder whether different words, situations, or actions mean the same thing.
- Are terminology, icons, colors, and button styles consistent across the screen?
- Does the screen follow platform conventions (Web, iOS HIG, Material Design)?
- Are primary/secondary action hierarchies consistent?
- Are spacing, typography, and alignment systematic?

## H5: Error Prevention
Eliminate error-prone conditions or confirm before committing.
- Are destructive actions guarded by confirmation?
- Are constraints, defaults, and input masks used to prevent invalid input?
- Is inline validation provided before submission?
- Are similar-looking actions sufficiently separated?

## H6: Recognition Rather than Recall
Minimize memory load by making elements, actions, and options visible.
- Are options visible rather than hidden behind memory?
- Do form fields have persistent labels (not placeholder-only)?
- Are recent items, suggestions, or autocomplete provided where useful?
- Is contextual information shown where decisions are made?

## H7: Flexibility and Efficiency of Use
Accelerators for experts without hindering novices.
- Are shortcuts, bulk actions, filters, search, or saved preferences available?
- Can frequent tasks be completed with minimal steps?
- Is personalization or customization supported where valuable?

## H8: Aesthetic and Minimalist Design
Interfaces should not contain irrelevant or rarely needed information.
- Is there a clear visual hierarchy and focal point?
- Is the primary CTA prominent and unambiguous?
- Is there clutter, redundancy, or competing emphasis?
- Is whitespace, contrast, and typography used effectively? `[A11y]` contrast checks

## H9: Help Users Recognize, Diagnose, and Recover from Errors
Error messages in plain language that precisely indicate the problem and suggest a solution.
- Are error messages specific, human-readable, and placed near the source?
- Do they explain how to fix the problem?
- Is user input preserved after an error?
- Are errors conveyed by more than color alone? `[A11y]`

## H10: Help and Documentation
Provide help that is easy to search, task-focused, and concise.
- Are tooltips, helper text, onboarding, or empty-state guidance available?
- Is help contextual and reachable from where it is needed?
- Is support (FAQ, chat, contact) discoverable?
