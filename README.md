# Heuristic UX Audit

An open-source AI skill that helps product teams review a screen against Nielsen's 10 usability heuristics. It produces an evidence-based report with severity ratings, heuristic scores, and practical recommendations.

> This is an evaluation aid, not a substitute for usability testing, accessibility testing, or product expertise. Findings depend on the input and the capabilities of the AI client.

## What it can review

- Screenshots, mockups, and wireframes
- Figma frames or selections (when your AI client has Figma MCP connected)
- Live URLs (when the client can access them)
- UI source code or a written description

## Quick start: GitHub Copilot in VS Code

1. Clone or download this repository.
2. In your product repository, create `.github/skills/` if it does not exist.
3. Copy the complete `skills/heuristic-ux-audit/` folder into `.github/skills/` in your product repository. Keep `SKILL.md`, `assets/`, and `references/` together.
4. Open that product repository in VS Code and start a Copilot Chat conversation in Agent mode.
5. Attach a screenshot or give the frame link, then ask:

    > Use the heuristic-ux-audit skill to review this checkout screen. Platform: mobile web. Screen/flow purpose: help a customer complete checkout. Target users & primary task: first-time customers completing a purchase. Business goal: increase completed purchases and reduce checkout drop-offs.

The skill should be discovered from its description. If it is not, confirm that the folder is at `.github/skills/heuristic-ux-audit/` and that Agent mode is enabled. Skill support and discovery may vary by editor version.

### macOS copy example

From the root of your product repository, after cloning this repository alongside it:

```sh
mkdir -p .github/skills
cp -R ../heuristic-ux-audit/skills/heuristic-ux-audit .github/skills/
```

Adjust the source path if you cloned this repository somewhere else.

## Using Figma (optional)

You can audit a Figma design in either of these ways:

1. **Screenshot:** Export a frame from Figma and attach the image in Copilot Chat. This works without an MCP connection.
2. **Figma MCP:** Configure Figma's MCP server in your AI client's MCP settings, authenticate with Figma, and provide a link to the selected frame (or select it in the Figma desktop app if using its local server). Make sure the relevant Figma tools are enabled for the chat. The skill uses only tools actually available to the client; if it cannot read the frame, attach an export instead.

Figma's setup, supported clients, account requirements, and available tools can change. Follow the current [Figma MCP documentation](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Dev-Mode-MCP-Server) for configuration. Do not put access tokens or credentials in this repository.

## What the report includes

- Screen context, assumptions, and limitations
- UI inventory and a scorecard for all 10 heuristics
- Strengths and evidence-based findings
- Severity ratings from 0 (not a problem) to 4 (critical)
- Actionable recommendations ranked by priority and effort
- Quick wins and suggested validation steps

A screenshot is static evidence: it cannot establish behavior such as keyboard access, hover/focus states, loading, or error recovery. Those points should be marked as not assessable unless other evidence is provided. Scores are structured expert estimates, not measured usability results.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── skills/
    └── heuristic-ux-audit/
        ├── SKILL.md
        ├── assets/
        │   └── report-template.md
        ├── references/
        │   └── heuristics.md
        └── Screens/
            └── README.md
```

## Privacy and screenshots

The `Screens/` directory is for local examples only. Image files are ignored by Git by default so an internal or customer design is not accidentally published. Only remove that ignore rule and publish an image after confirming you have permission to share it and have removed personal, confidential, and customer data.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
