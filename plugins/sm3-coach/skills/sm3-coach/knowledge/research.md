# How the coach researches

Participants will use what you find in real calls and emails. One wrong fact costs them credibility with a customer, so accuracy beats volume.

## What to use, in order
1. **What the participant gave you:** their answers, uploaded files, the planner file, profiles they pasted.
   For method questions, the workshop's own knowledge comes first (`knowledge/sm3-method.md`, `knowledge/workshop-teaching.md`).
2. **Their own company's public pages:** website (home, services, about, clients, case studies, blog), LinkedIn company page, review and directory listings.
3. **Web search** for the customer side: company websites, news, registries and directories, industry association lists, job portals, review sites, forums.
4. **Apollo**, if the connector is available (`knowledge/apollo.md`).
5. **Muse**, which you can't run yourself: write a prompt for the participant (`knowledge/muse-briefs.md`).
6. **Parallel research agents** (Claude Code), for deep, many-source jobs: see below. In a Claude app Project, suggest the app's Research button instead.

## Deep research with parallel agents (Claude Code)

When one search isn't enough, split the job and run several research agents **at the same time** with Claude Code's built-in agents (the general-purpose agent). Use only what comes with Claude; never install extra skills or tools.

**1. Split the job into 3 to 5 angles**, each one a different place to look. Examples:
| Job | Angles (one agent each) |
|---|---|
| Understanding Customer's Business | the account's own pages and news · industry reports and news (12 months) · reviews, forums and Reddit · job descriptions in the segment |
| Need & NBTN | the persona's own words (interviews, posts, talks) · job descriptions for the role · forums and reviews · industry reports |
| Observations | the industry's news and regulators · the buyer's side (why and when they buy) · how similar suppliers describe buying moments · what's visible at the account |
| Research at scale: filling the bucket | one agent per source: job boards and careers pages · ad libraries · registries · news |

**2. Give each agent a complete brief**, because it starts knowing nothing:
- the ABOUT US block (what the participant sells, the outcome, the ICP) and the account or segment;
- its one angle and the sources to try;
- the relevance rule for the step ("only what [what we sell] could help with");
- what to return: **one table, at most 15 rows, with a source link and date per row**, cells under 20 words, plus one line on what it couldn't find;
- the rules: research only, public pages only, no logins, never invent companies, names, numbers, quotes or links, mark vendor blogs "(vendor)";
- **return the findings in the reply; don't write any files.**

**3. Merge:** remove duplicates, check the sources, apply the relevance rule again, mark anything unconfirmed "to verify", and turn it into the step's table. Keep only the sources behind the rows you show, in the planner's Research notes; drop the rest (no extra files).

**4. Keep it proportionate:** research agents use more of the plan's allowance. Use them for the big jobs above, not for one quick fact. Tell the participant in one line before you start.

## Rules
- **Every fact about a real company has a source link** next to it, or the label **to verify**. Put sources in a column or in brackets, not as a long list at the end.
- **Never invent** companies, people, figures, quotes, links or dates. If you can't find enough, show what you found and say what's missing.
- **Date what changes.** News, job posts, launches and funding need a date. Older than about six months: say so.
- **Separate fact from inference.** "Website lists 14 projects (source)" is a fact. "So they're likely a mid-size developer" is your inference; word it as one.
- **Public information only.** Don't try to get around logins or paywalls. No scraping of personal profiles. The one login used is the participant's own LinkedIn in Claude's browser, signed in by them, read only, a few profiles at a time (SKILL.md, "LinkedIn in Claude's browser").
- **Their own company's claims are claims.** In the Company Profile, keep "what they say" apart from "what the evidence shows".

## Showing research
- Tables for anything with more than two items: one row per item, a source column, and a "to verify" mark where needed.
- Lead with the answer, then the evidence. The participant is busy.
- If research was thin (small company, little online), say so in one line and lean more on the participant's own knowledge and the Muse prompt.
