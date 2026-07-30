# Game Compliance Toolkit

Two documents for auditing and tracking legal/compliance requirements on games built on the Fortis Platform SDK.

## Files

### [`game-legal-compliance-checklist.md`](./game-legal-compliance-checklist.md)
**What it is:** A checklist template for auditing a single game's codebase against compliance requirements (auth, age gate, ToS/Privacy Policy, consent management, geo-fencing, attribution/analytics, loot boxes, ads, settings, support, IAP).

**When to use it:** Hand this to an AI agent (or a human reviewer) together with a link to a game's repo. The agent reads the codebase and fills in `Status` / `Notes` for every item, then produces an Audit Summary of what's missing or partial.

**Not covered by this template:** territory-specific gambling/loot-box licensing beyond the named blocked territories, data subject rights, COPPA/child-directed rules, platform policy compliance, and IP/trademark/licensing — these require separate legal review (see Section 12 of the template).

### [`clickup-tagging-playbook.md`](./clickup-tagging-playbook.md)
**What it is:** A process playbook for taking the findings of a codebase audit (see above) and reflecting them in ClickUp — tagging the relevant tasks in a release checklist with a custom field/value representing a release stage (e.g. `Prototype Release Stage = US+PH no IAP`), then creating a filtered view for that stage.

**When to use it:** After you have a game repo, a target ClickUp list, and a custom field + value to tag with. It covers how to find the correct list, which tasks to tag (and which not to), stage-specific rules (no-IAP, loot boxes, DSR, Release Checklist copies), and how to report back.

## How the two fit together

1. Audit the game's code using the **compliance checklist** template to understand what's actually implemented.
2. Use those findings as input to the **ClickUp tagging playbook** to mark up the relevant release-checklist tasks and create a filtered view for the release stage.

## How this relates to the human QA spreadsheet and ClickUp

The compliance checklist above is one piece of a three-piece system. Each piece answers a different question, for a different audience, at a different point in the release lifecycle:

| Piece | Question it answers | Audience | When it runs |
|---|---|---|---|
| **ClickUp** | What release-gating work exists, who owns it, is it done? | PM/leads, whole team | Ongoing, kickoff to ship |
| [`game-legal-compliance-checklist.md`](./game-legal-compliance-checklist.md) | Does the *codebase* actually implement each legal requirement? | Devs / an auditing agent, reading code | Any time, even pre-build (code review) |
| **QA spreadsheet** ("Prototype Game Legal QA") | Does the *running build* behave correctly per territory/platform? | Human QA testers, on a real build/device | Once a testable build exists, pre-release sign-off |

**Why they're not the same list:** the checklist verifies the implementation exists in the code; the QA spreadsheet verifies that implementation actually works at runtime, broken out per territory and platform (e.g. separate rows for Android vs iOS age APIs, EU/UK vs US OneTrust flows) — detail that doesn't belong in a code-audit checklist. A requirement typically appears once in each, worded for its audience, and both should be updated together if a requirement's wording changes.

**ClickUp is the umbrella**, not a mirror of either — it tracks release-gating work that isn't implementation-verifiable in code or in a build at all (e.g. trademark/domain name registration, OSS license scans, app store listing content, publisher agreements and vendor DPAs, platform certification, ToS/PP document legal drafting, insurance/IP clearance). Those items are closed out on their own (a filing confirmation, a scan report) attached directly to the ClickUp task — they're intentionally absent from both the checklist and the QA spreadsheet, not a gap in either.
