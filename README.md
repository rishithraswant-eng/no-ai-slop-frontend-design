# No AI Slop Frontend Design

A frontend design skill for coding agents that turns short briefs into responsive websites and applications. It guides layout, typography, color, imagery, interaction design and review of the running interface.

## Installation

Run this command from the project where you want to use the skill.

```sh
npx skills add rishithraswant-eng/no-ai-slop-frontend-design --skill no-ai-slop-frontend-design
```

## Usage

In Codex, invoke the skill directly with a brief like this one.

> $no-ai-slop-frontend-design Build a mobile rehearsal room booking flow. Make it easy to compare available times and recover if a slot becomes unavailable.

Agents that support automatic discovery can also select the skill from its description. Selection depends on the agent and the other skills it has loaded.

## Design process

The agent identifies the audience and primary task, compares two reading orders, then chooses a composition using the available content. Explicit design requirements take priority over the defaults.

For a wedding invitation, the agent plans the artwork around the couple's names, assigns distinct roles to the navigation bar and sidebar, and checks whether guests can reach the response form on a phone. For a dispatch dashboard, it decides whether urgency or geography should determine the first view.

The skill asks the agent to inspect rendered layouts, test the main interaction and report anything it could not verify. Image generation, browser inspection and live 3D rendering depend on the tools available in the host environment.

## Package contents

- [Core instructions](skills/no-ai-slop-frontend-design/SKILL.md)
- [Typography, color and surface choices](skills/no-ai-slop-frontend-design/references/visual-decisions.md)
- [Product layout examples](skills/no-ai-slop-frontend-design/references/directions.md)
- [Wedding invitation walkthrough](skills/no-ai-slop-frontend-design/references/invitation.md)
- [Lighting and materials](skills/no-ai-slop-frontend-design/references/materials.md)
- [Photography, motion and rendering techniques](skills/no-ai-slop-frontend-design/references/effects.md)
- [CSS surface examples](skills/no-ai-slop-frontend-design/assets/surfaces.css)

The package includes Markdown instructions and CSS examples. Projects supply their own fonts, imagery and rendering dependencies.

## Evaluation

The [evaluation protocol](evaluation.md) compares baseline performance, explicit invocation and automatic discovery. Comparative results are pending.
