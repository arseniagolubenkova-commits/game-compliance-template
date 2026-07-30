# Playbook: Tagging ClickUp Tasks from a Game Codebase Audit

## Inputs from the operator

The operator provides three things:
1. **A link to the game's code repository.**
2. **A link to a ClickUp list** where tags need to be applied.
3. **A custom field and value** to tag tasks with (e.g. field "Prototype Release Stage" → value "US+PH no IAP").

## Step 1. Clone and audit the repository

- Clone the repository locally.
- Use [`1.1 GAME_LEGAL_COMPLIANCE_TEMPLATE.md`](./1.1%20GAME_LEGAL_COMPLIANCE_TEMPLATE.md) (in this same repo) to structure the audit — go through its checklist items against the game's codebase and fill in Status/Notes as described in that template's own instructions. The filled-in template is the evidence base for which tasks get tagged in the steps below.
- Go through the codebase to determine which features are actually implemented (not just referenced in ClickUp tasks).
- Pay attention to:
  - Randomized reward mechanics (wheel/loot mechanics, gacha, etc.) — see the Loot Boxes rule below.
  - Whether IAP (in-app purchases) is implemented at all, and in what form.
  - Which social/UGC/chat/AI features are implemented vs. stubbed out or absent.
- **Do not determine target countries/regions from the code.** Countries are never inferred from the codebase — they must be confirmed with the person assigning the tasks (the operator). If unclear which countries apply to the current tag, ask.

## Step 2. Find the correct list in ClickUp

**Important:** a URL like `https://app.clickup.com/{workspace}/v/l/{view_slug}?pr={parent_id}` points to a *view*, not directly to a *list ID*. No available tool resolves such a URL to a list ID directly, and unauthenticated `WebFetch` only returns a ClickUp app interstitial page.

So:
- Use `clickup_get_workspace_hierarchy` to find the folder referenced by `pr` (parent id) in the URL, then look at all lists inside it.
- **Watch for duplicates:** a folder can contain several similarly-named lists (e.g. "Hyperlight - Legal Checklist" and "(GPT test) Hyperlight - Legal Checklist"). The name returned by different tools (`get_workspace_hierarchy` vs. `filter_tasks`/`get_task`) can differ (a typo was observed in one response) — trust the name visible at the task level (`filter_tasks`/`get_task`) over the hierarchy tree.
- If the operator says afterward "I don't see any changes" / "it's empty" — this almost always means the wrong list was touched. Re-check the number of lists in the folder before assuming a write bug.
- Double-check that writes actually landed via `clickup_get_task` with `include: ["custom_fields"]` on 1-2 tasks — if the value is there, the write succeeded and the issue is the operator looking at a different list/view.

## Step 3. Determine relevant tasks (tagging categories)

Tag:

1. **The Release Checklist branch** — the parent task (usually `[name] Release checklist`, `task_type: milestone`) and all its subtasks (including nested subtasks).
2. **Core legal/process tasks** needed for any release regardless of feature set (OneTrust setup, ToS/PP, DSR process setup, Forge/geo-fencing config, age APIs, content moderation, AI review, player support tool, bootflow, etc.).
3. **The country/countries for this release**, as confirmed by the operator (never inferred from code). If a given region has no dedicated task in the checklist, that's fine — not every region needs a separate task.
4. **Features confirmed present in the code** (Custom User Names, Leaderboards, Push Notifications, Ad Monetization, etc. — based on the actual audit, not the task name alone).
5. **Loot Boxes / randomized mechanics** — see the dedicated rule below.

Do not tag:
- Countries not confirmed as part of this release by the operator.
- Features not implemented in the code (social features, UGC, AI avatars, chat, streaming, etc. if absent from the codebase).
- IAP-dependent tasks (Cash Shop, Subscriptions, Web Store, Gifting) — **if the tag includes "no IAP"**.
- Parental-consent-specific tasks (unless part of the tag/scenario).
- Granular DSR-execution tasks — see rule below.
- Generic brand/trademark one-off tasks not tied to a specific release stage (e.g. "clear MVP name", "secure domain names").

## Stage-specific rules (confirmed by the operator)

### "no IAP" in the tag name
If a tag includes **"no IAP"**, it means there are **no purchases at all** in this build/stage, even if the code physically contains places for purchases (e.g. an inactive shop). Any task tied specifically to implementing/enabling payments (Cash Shop, Subscriptions, Web Store, Gifting, etc.) is **not tagged** in that case.

### Loot Boxes
**Loot Boxes are always tagged** whenever the code contains a randomized reward-granting mechanic (e.g. a wheel of fortune, a random loot box, a gacha mechanic) — **regardless of whether it's paid or not**. The presence/absence of IAP does not affect this rule: the fact of reward randomization alone is sufficient grounds to tag Loot Boxes.

### DSR (Data Subject Rights) tasks
At this stage (prototype release), only the **general process-setup task** is tagged ("Set Up DSR Requests Process", etc.). Granular **automated** DSR tasks (e.g. "Automated Player Data Deletion (by Soft Launch)") are **not tagged** — manual DSR processes are sufficient at this stage. Manual DSR execution tasks (Manual Player Access Request, Manual Player Data Deletion, Manual Player Correction Request, etc.) are also not tagged separately when the checklist already has a general process-setup task — only the process itself is tagged, not its execution sub-items.

### Release Checklist copy — applies every time you tag
**Every time tags are assigned**, check whether a Release Checklist parent task already exists whose name matches the current stage. If it does not exist, always create a copy of the Release Checklist branch (parent task + all subtasks) with the stage name appended to the end of the copy's title (e.g. `[name] Release checklist - US+PH no IAP`). That copy is the one that gets tagged with the stage value — never the original generic branch. This is not limited to "new stages" in the abstract — it's a check done on every tagging pass: does the stage-named parent already exist? If not, create it first.

### Ambiguous cases
If it's unclear whether to tag a task for a new stage/tag (e.g. an unfamiliar feature category comes up) — **ask the operator**, don't decide silently by analogy.

## Step 4. Apply the tags

For each relevant task, call `clickup_update_task` with:
```json
{
  "task_id": "<task_id>",
  "custom_fields": [
    {"id": "<custom_field_id>", "value": "<option_id>"}
  ]
}
```
`custom_field_id` and `option_id` come from `clickup_get_custom_fields` at the list level (drop_down field, values by `orderindex`).

**Rate limits:** ClickUp's write API has a fairly strict rate limit (a multi-hour lockout was observed after exhausting it). For a large batch of tasks:
- Don't try to tag everything in one uninterrupted burst without accounting for the limit.
- If `Rate limit exceeded` is hit — record which tasks succeeded and which didn't, tell the operator, and retry the rest after the wait window stated in the error.

## Step 5. Create a view filtered by the new tag

After tagging all relevant tasks, create a **new view** on the same list, filtered by the custom field = the current tag value (e.g. `Prototype Release Stage = US+PH no IAP`), using ClickUp's view DSL (`clickup_create_view` with `configure: 'FILTER "Prototype Release Stage" = "US+PH no IAP"'`), so the operator has a ready-made filtered view for this stage.

## Reporting back to the operator

- Do **not** list a link to every individual tagged task.
- Share only the **link to the filtered view** for the current tag.
- Always close with a note on **what else in the codebase could be legally relevant but wasn't covered** by the tagging pass (e.g. features present in code with no matching checklist task, ambiguous mechanics, third-party SDKs/data flows spotted but not reflected in any task) — so the operator can decide whether follow-up tasks are needed.

## Checklist before saying "done"

- [ ] Found the correct list (not a duplicate/test list).
- [ ] Countries for this tag were confirmed with the operator, not inferred from code.
- [ ] Checked whether a stage-named Release Checklist parent already exists; if not, created the copy (with stage suffix) and tagged that copy instead of the original.
- [ ] Spot-checked at least a few tagged tasks via `get_task` with `include: custom_fields`.
- [ ] Loot Boxes tagged if randomized mechanics are present (regardless of IAP).
- [ ] IAP tasks left untagged if the tag includes "no IAP".
- [ ] Automated DSR tasks left untagged.
- [ ] Created a view filtered by the current tag.
- [ ] Reported back with only the filtered view link (not per-task links), plus a note on any code findings not yet reflected in a task.
