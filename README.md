# Game Compliance Toolkit

Two documents for auditing and tracking legal/compliance requirements on games built on the Fortis Platform SDK.

## Files

### [`1.1 GAME_LEGAL_COMPLIANCE_TEMPLATE.md`](./1.1%20GAME_LEGAL_COMPLIANCE_TEMPLATE.md)
**What it is:** A checklist template for auditing a single game's codebase against compliance requirements (auth, age gate, ToS/Privacy Policy, consent management, geo-fencing, attribution/analytics, loot boxes, ads, settings, support, IAP).

**When to use it:** Hand this to an AI agent (or a human reviewer) together with a link to a game's repo. The agent reads the codebase and fills in `Status` / `Notes` for every item, then produces an Audit Summary of what's missing or partial.

**Not covered by this template:** territory-specific gambling/loot-box licensing beyond the named blocked territories, data subject rights, COPPA/child-directed rules, platform policy compliance, and IP/trademark/licensing — these require separate legal review (see Section 12 of the template).

### [`clickup-tagging-playbook.md`](./clickup-tagging-playbook.md)
**What it is:** A process playbook for taking the findings of a codebase audit (see above) and reflecting them in ClickUp — tagging the relevant tasks in a release checklist with a custom field/value representing a release stage (e.g. `Prototype Release Stage = US+PH no IAP`), then creating a filtered view for that stage.

**When to use it:** After you have a game repo, a target ClickUp list, and a custom field + value to tag with. It covers how to find the correct list, which tasks to tag (and which not to), stage-specific rules (no-IAP, loot boxes, DSR, Release Checklist copies), and how to report back.

## How the two fit together

1. Audit the game's code using the **compliance checklist** template to understand what's actually implemented.
2. Use those findings as input to the **ClickUp tagging playbook** to mark up the relevant release-checklist tasks and create a filtered view for the release stage.
