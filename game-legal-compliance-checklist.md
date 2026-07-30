# Game Legal Compliance Checklist

A compliance checklist for web and native game apps using the Fortis Platform SDK. Use this to audit a game's compliance posture and identify gaps before launch or during ongoing review.

Fill in the **Status** column with: `✅ Covered` / `⚠️ Partial` / `❌ Missing` / `N/A`.

**If the goal is to tag ClickUp release-checklist tasks from this audit** (rather than just producing an audit report), use [`clickup-tagging-playbook.md`](./clickup-tagging-playbook.md) (in this same repo) — it takes the findings from this checklist as input and describes which ClickUp tasks to tag, stage-specific rules (no-IAP, loot boxes, DSR, Release Checklist copies), and how to report back.

---

## Agent Instructions

You are a compliance auditor. Your job is to audit this game's codebase and documentation against every requirement in this checklist, then return this document with the **Status** and **Notes** columns filled in for every item.

**How to run this audit:**

1. Read the **Game Profile** section below and fill it in first using what you find in the codebase (package.json, config files, env files, README, platform-specific build configs).
2. For each checklist item, search the codebase for evidence. Look in:
   - Auth / session logic
   - Age gate and compliance flow code
   - SDK config and initialisation files
   - Settings / consent UI components
   - Environment variables and feature flags
   - API route handlers
   - Legal document files or proxy routes
   - Attribution and analytics modules
3. Fill in **Status** using: `✅ Covered` / `⚠️ Partial` / `❌ Missing` / `N/A`
4. Fill in **Notes** with: the file path and line number where you found evidence, or a short explanation of why it is missing or partial.
5. Skip sections marked _(if applicable)_ if the Game Profile confirms they do not apply.
6. At the end, append a **## Audit Summary** section listing all `❌ Missing` and `⚠️ Partial` items with a recommended action for each.

**Do not guess or assume coverage — only mark `✅ Covered` if you found concrete evidence in the code or config.**

---

## How to Use This Document

1. Complete the **Game Profile** section first — answers here determine which sections are mandatory.
2. Work through each section. Mark status and add notes per item.
3. Sections marked _(if applicable)_ are conditional on platform or monetization model.
4. All `❌ Missing` items must have an owner and target date before launch.

---

## Game Profile

| Field | Value |
|---|---|
| Game name | |
| Platform(s) | Web / iOS / Android / PC / Console |
| Target regions | e.g. EU, US, Global |
| Monetization model | IAP / Subscription / Ads / Free / Hybrid |
| Contains loot boxes or gacha | Yes / No |
| Contains ads (in-game) | Yes / No |
| Uses third-party attribution/analytics | Yes / No |
| Has a backend/accounts system | Yes / No |
| Date of the report | Date |


---

## 1. Authentication & Player Identity

| # | Requirement | Status | Notes |
|---|---|---|---|
| 1.1 | Guest / anonymous player creation with unique ID | | |
| 1.2 | Session token storage and refresh logic | | |
| 1.3 | Logout and token revocation | | |
| 1.4 | Auth state persists across app resume | | |

---

## 2. Age Gate

Under-18 players must be **blocked from entering the game entirely** at the age gate. There is no partial access.

**Ownership:** Age thresholds, `canPlay` determination, and consent type per territory are owned by **Forge** (the compliance config backend). The platform SDK calls Forge at runtime to resolve these values. The game client must never hardcode age thresholds — it reads only the SDK result.

| # | Requirement | Status | Notes |
|---|---|---|---|
| 2.1 | Age prompt shown to new players before any gameplay | | |
| 2.2 | The `canPlay` decision is made by Forge via the platform SDK — the client only reads the result, never makes the decision itself | | |
| 2.3 | Age gate is not skippable via URL manipulation, deep-link, or back navigation | | |
| 2.4 | Age data stored server-side | | |
| 2.5 | Returning players re-prompted if agreements have been updated | | |
| 2.6 | Age gate shown again after logout if logout is available in the game | | |
| 2.7 | Underage cooldown / retry logic defined (how long before player can re-attempt) | | |
| 2.8 | Verified end-to-end that players under 18 are fully blocked from the game — no partial, read-only, or spectator access of any kind | | |

---

## 3. Terms of Service & Privacy Policy

| # | Requirement | Status | Notes |
|---|---|---|---|
| 3.1 | TOS/Privacy shown and accepted before gameplay | | |
| 3.2 | Acceptance stored and timestamped per player | | |
| 3.3 | Updated agreements re-presented when version changes | | |
| 3.4 | TOS and Privacy Policy links direct players to the relevant web-pages | | |
| 3.5 | Acceptance is affirmative (checkbox or explicit button), not pre-ticked | | |
| 3.6 | ToS/PP acceptance is recorded in Forge, per user, as the source of truth for compliance status | | |

_(Links to ToS/PP being accessible in-app at any time, without login, are covered under Settings Screen 9.1/9.2 — not duplicated here.)_

---

## 4. Consent Management

OneTrust must be integrated **from launch**. It is the single mechanism for consent across all regions.

**Ownership of consent type:** The per-territory consent type (GDPR / USA / nonGDPR) is resolved by **Forge** via the platform SDK at startup. The game client uses the SDK-returned compliance sequence to determine which consent flow to run — it does not resolve this itself.
- **All regions**: Settings shows a **"Your Privacy Choices"** section — this exact label is legally required. Tapping it opens the OneTrust opt-out flow.

| # | Requirement | Status | Notes |
|---|---|---|---|
| 4.1 | OneTrust integrated and active at launch (domain ID configured) | | |
| 4.2 | OneTrust initialises before any non-essential tracking or attribution starts | | |
| 4.3 | Consent collected before non-essential services activate | | |
| 4.4 | Consent choices persisted and re-applied on app resume | | |
| 4.5 | Withdrawing consent stops non-essential tracking immediately | | |
| 4.6 | Non-essential services (attribution, targeting ads) disabled when consent is denied | | |
| 4.7 | Consent UI is not a dark-pattern (no pre-selected "accept all", no buried reject) | | |

_(The "Your Privacy Choices" section itself is checked under Settings Screen 9.3 — not duplicated here.)_

---

## 5. Geo-Fencing & Regional Access Control

| # | Requirement | Status | Notes |
|---|---|---|---|
| 5.1 | Geo-IP check runs at startup before gameplay | | |
| 5.2 | Blocked regions show a clear, non-dismissible block screen | | |
| 5.3 | Blocked-region determination is server-side via Forge / platform SDK | | |
| 5.4 | Regional compliance sequence resolved from geo-IP | | |

---

## 6. Attribution & Analytics

| # | Requirement | Status | Notes |
|---|---|---|---|
| 6.1 | First-party analytics runs regardless of consent (session/perf only) | | |
| 6.2 | Analytics session starts after auth so events inherit the authenticated player ID | | |
| 6.3 | Third-party attribution only starts after consent is confirmed | | |
| 6.4 | Attribution stops immediately if consent is withdrawn | | |
| 6.5 | Attribution suppressed for players who opted out via "Your Privacy Choices" | | |
| 6.6 | ATT prompt shown on iOS before attribution initialises (native builds) (only applicable for IOS) | | |
| 6.7 | No PII sent in analytics event payloads | | |

---

## 7. Loot Boxes / Gacha _(if applicable)_

Loot boxes and gacha mechanics are **not available** in the following territories — they must be removed or disabled for players in these regions:

- **Belgium**
- **Iraq**
- **Pakistan**
- **Qatar**

| # | Requirement | Status | Notes |
|---|---|---|---|
| 7.1 | Loot box / gacha mechanics disabled for players in Belgium, Iraq, Pakistan, and Qatar or the game is unavailable in these countries | | |
| 7.2 | Drop rates for all randomised items disclosed in-game, specifically on a per-item basis, at the point of purchase, before the player commits | | |
| 7.3 | Drop rates are accurate and auditable | | |
| 7.4 | Pity system / guaranteed-drop disclosed if present | | |
| 7.5 | Loot boxes / Gacha are disabled for players below Forge age threshold called Loot box or the entire game is age gated for players below 18 | | |
| 7.6 | Virtual currency exchange rate to real money is disclosed (only applicable if the game is launched in the EU)| | |

---

## 8. In-Game Advertising _(if applicable)_

| # | Requirement | Status | Notes |
|---|---|---|---|
| 8.1 | Targeted/behavioural ads only shown after consent confirmed (OneTrust C0004 or equivalent) | | |
| 8.2 | Targeted/behavioural ads disabled when consent is denied or withdrawn. Contextial ads are shown instead | | |
| 8.3 | All (Targeted/behavioural and contextual) ads are disabled for players below Forge age threshold called Trackers (non-essential) or the entire game is age gated for players below 18  | | |

---

## 9. Settings Screen

The Settings screen must surface the following. Each must be present and functional before launch.

| # | Requirement | Status | Notes |
|---|---|---|---|
| 9.1 | Link to Terms of Service | | |
| 9.2 | Link to Privacy Policy | | |
| 9.3 |"Your Privacy Choices" section, opens OneTrust preference center | | |
| 9.4 | "Delete Account" or "Delete Data" button in the settings, that opens a support communication tool or an automated deletion flow (best practice for Android, required for IOS) | | |
| 9.5 | Support entry point: Helpshift in-app help centre if integrated, otherwise a visible support email address | | Fallback: support email acceptable for V1 |

---

## 10. Customer Support

| # | Requirement | Status | Notes |
|---|---|---|---|
| 10.1 | Support channel can receive and handle data deletion requests | | |
| 10.2 | FAQ / help content published and linked | | V1 fallback: email acceptable |

_(Helpshift integration / support email fallback itself is checked under Settings Screen 9.5 — not duplicated here.)_

---

## 11. In-app purchases

| # | Requirement | Status | Notes |
|---|---|---|---|
| 11.1 | In-app purchases are disabled for players below Forge age threshold called IAP = Loot Boxes or the entire game is age gated for players below 18 | | |

---

## 12. What This Checklist Does NOT Cover

The following require separate legal review and are out of scope here:

| Area | Where to look |
|---|---|
| Territory-specific gambling / loot box licensing beyond the blocked territories (NL, KR, JP, TW) | Legal counsel per jurisdiction |
| Data subject rights | Legal counsel |
| COPPA / child-directed game rules | Legal counsel |
| Platform policy compliance (App Store, Google Play) | Platform guidelines |
| Intellectual property / trademark / licensing | Legal counsel |


---

_Last updated: 2026-06-19. Review this document before each major release._