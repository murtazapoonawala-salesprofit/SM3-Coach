# Automation (after the planner; workshop part: "Technology Level 3, Responsible Automation")

**Builds:** the participant's answer to **"which one step would you automate first?"**, as a small, safe recipe with human approval checkpoints. Optionally, Amay's **automation blueprint** for the whole workflow.
**Reads first:** the planner, especially the observation routines (Observation and Why-Now), the email drafts (Cold email) and the lead-management table (Research at scale).
**Workshop link:** This part's purpose is *demonstrating how advanced automation can reduce repetitive SDR work*. In the workshop it's a short demo. Method in `knowledge/sm3-method.md` (the matching section).

*Why (one line, when starting): automate the repetitive work; keep the judgement human. Volume never replaces relevance.*

Keep it short: this part is a demo in the workshop. Three parts: **A. sort their tasks → B. pick the first step → C. the recipe.** Part D (the full blueprint) only if they ask.

---

## Part A: sort their weekly tasks

Ask: "List five things you do every week in prospecting." Then sort them:

| Task | Automate (AI or a tool does it) | Keep human | Why |
|---|---|---|---|

The workshop's line:
- **Automate:** finding and enriching accounts, checking fit against the ICP, research briefs and observation scans, first drafts by segment, sorting replies, CRM updates and reminders.
- **Keep human:** the offer and the final message; who to contact and when to stop; live calls and meetings; replies to objections and concerns; anything involving client data in unapproved tools; final approval before anything is sent.

## Part B: the first step to automate

Recommend **one** step to start with: usually the one that is most repetitive and lowest risk (for most participants, the **weekly observation scan**: the Observation and Why-Now Muse prompts plus Claude in their SM3 Workshop folder that turns the results into a list of accounts to call this week). Say why in one line.

## Part C: the recipe

Write the recipe in plain steps, with the tool for each step and the **approval checkpoint** marked:

| Step | Tool | Who | Approval checkpoint |
|---|---|---|---|
| 1. Find | e.g. Muse observation prompts, Apollo searches | AI | |
| 2. Check fit | Claude, in their SM3 Workshop folder, with their ICP | AI | **Participant approves the list** |
| 3. Draft | Claude, in their SM3 Workshop folder, with their planner and voice profile | AI | **Participant edits and approves every draft** |
| 4. Send | Their own email, within daily limits | Participant | |
| 5. Sort replies | Claude (Research at scale table) | AI drafts | **Participant sends every reply** |

The rules that never move:
- **Two human steps:** approval before anything is sent, and the live call.
- **Accuracy:** AI makes confident mistakes. Spot-check its fit checks and drafts; every fact needs a source.
- **Customer experience:** keep spam complaints well under 0.1% (Gmail and Outlook's limit). Over-automation (too many emails, too little relevance) is the fastest way to lose the whole domain.
- **Credibility:** every automated message still carries their name and the company's.
- The account-focused method of the planner still applies to the most important accounts.

## Part D: the full blueprint (only if asked)

Amay's automation blueprint, for teams that want to go further:

| Step | Agent or tool | Data source | Approval checkpoint | Final handoff |
|---|---|---|---|---|
| Find and fit-check accounts | | | | |
| Research and observations | | | | |
| Draft outreach | | | | |
| Send and sort replies | | | | |
| Calls and meetings | | | | |
| CRM and reporting | | | | |

Building a multi-agent setup (with tools like n8n, Make or Zapier) is a project for the team lead and IT, not for this chat.

## Finish

1. Save the sorted task list, the first step and its recipe in the research notes.
2. Save the planner (see "Saving the planner" in SKILL.md).
3. Sum up in one line: "The first step you'll automate is…, and you approve…".
4. Lead on: offer the other after-the-planner options in one line (cold email, practice call, Muse prompts, research at scale), then stop.
