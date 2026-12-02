# Research at Scale (after the planner; workshop part: "Technology Level 2, Integrated Customer Research")

**Builds:** (A) **the bucket**: more companies like the model account, found with its observation, and what carries over to each; (B) the **Integrated Customer Intelligence Brief** for one bucket company, done in one go (this is AI Lab 2); and (C) a **lead-management plan** for sorting and answering replies.
**Reads first:** the whole planner, especially the bucket rule (Observation and Why-Now). The model account's finished rows are the model for every bucket company.
**Workshop link:** This part's purpose is *connecting research, CRM and AI into a repeatable workflow*. Method in `knowledge/sm3-method.md` (the matching section).

*Why (one line, when starting): you've worked one account through every step. Now we use its observation to find many more companies like it that have a reason to talk now, and reuse that work for each.*

Keep Amay's names: Technology Level 2, Integrated Customer Intelligence Brief, AI Lab 2.

---

## Part A: fill the bucket

**The bucket rule** is the ICP plus one observation, e.g. *"cyber security companies in India, 200 to 2,000 staff, hiring a sales head or sales manager now"* or *"mid-size developers in Pune running new-launch ads on Meta"*. If there's no bucket rule yet, build it first: Our ICP + the planner's observation (or the closest one that can be found at scale: a job board, an ad library, a registry, an Apollo filter). Show it in one line, with the three choices (SKILL.md).

### A1. Sharpen the search (one message)

Turn the rule into exact search terms and ask them to confirm or edit:

| What | Search terms |
|---|---|
| Observation, exactly | e.g. job titles "Head of Sales", "Sales Manager", "Regional Sales Manager", "VP Sales"; or "new project launch" ads |
| Time window | e.g. posted in the last 30 days; ads started in the last 60 days |
| Who (ICP) | industry words, location, size range |
| Leave out | current clients, companies already in talks, the model account, **competitors** (companies that sell what we sell; for a recruitment firm, other recruitment and staffing firms), jobs posted by recruitment agencies on a client's behalf |

Then stop and wait.

### A2. Find the companies (research first, then one reply)

Use every route that suits this observation (the observation source guide in `knowledge/muse-briefs.md`):
- **Muse signed in, for hiring observations (the main route):** LinkedIn Jobs is the most complete and up-to-date place for open roles. Give the **logged-in job search** prompt (`knowledge/muse-briefs.md`): Muse searches LinkedIn Jobs, then Naukri and Indeed, with the ICP filters, while signed in to the participant's own account. They sign in themselves in Muse's browser; Muse only reads listings. Say the one-line LinkedIn risk note once.
- **Claude + Apollo** (if the connector is available): company search with the ICP filters plus the job-postings filter, or job postings checked company by company (`knowledge/apollo.md`, Route C). A good second check, but it can miss roles posted only on LinkedIn. Each company search or job-postings check costs 1 credit: give the total first and wait for a yes. No contacts, no enrichment.
- **Claude's own web search:** careers pages, public job boards, registries, news.
- **Muse on public pages:** for other observations, one ready-to-paste prompt for this one observation (`knowledge/muse-briefs.md`, per-observation template, with the model account as the example). Good for ad libraries, registries and news.
- **Yourself, logged in** (if they'd rather not let Muse sign in): a 10-minute routine. For hiring, e.g.: *LinkedIn > Jobs > search "Head of Sales" > Date posted: past week > Location: India > Industry: Computer and Network Security > note the companies (not agencies) > paste the names here.* Same idea on Naukri and Indeed.

Show what you found, plus the Muse prompt (and the do-it-yourself routine as a fallback), in one reply:

| # | Company | City | Size clue | Observation seen (what exactly) | Date | Source link | Found by | Fits ICP? |
|---|---|---|---|---|---|---|---|---|

Then: "Run the Muse prompt and your own search when you can, and paste the results here. Or say 'go on' to work with these."

### A3. Check and sort

When results come back (follow "When Muse's results come back" in `knowledge/muse-briefs.md`):
- **Fit check:** drop companies outside the ICP (wrong size, location or type) and say how many you dropped.
- **Observation check:** the three tests (recent, related, checkable). Agency job posts, old ads and news-only mentions don't count until confirmed at the source.
- Remove duplicates, current clients, competitors and the model account.
- Sort: **Hot** (observation in the last 30 days, strong fit) · **Warm** (observation older, date unknown, or fit less sure) · **Later** (fits, no observation now: check again next month).
- **Undated job posts:** a role seen open today but with no posting date is **Warm (date unknown)**, with "seen open on [date]". Move it to Hot once LinkedIn Jobs, Naukri or the Muse logged-in search shows it was posted in the last 30 days.

Ask them to pick **10 to 20 companies** to work this month. Save them in the planner's "My bucket" section.

### A4. What carries over from the model account

Show what they can reuse, so each bucket company takes minutes, not hours:

| Planner box | Reuse as it is | Change for each company |
|---|---|---|
| Relevance score | The four checks | Score each company quickly; park any at 6 / 12 or less |
| How they make money · Challenge | The segment-level lines ("True for the segment") | One fact checked for this company |
| Decision influencers | The same 2 or 3 roles | The names (find and check on LinkedIn or Apollo) |
| Need · NBTN · Discovery questions | Same persona, same needs | Nothing, unless something public says otherwise |
| Observation · Why-Now | The Why-Now template | This company's own observation, date and link |
| Pitch · UMO · BCA/MCA | As they are | Nothing |
| Email 1 and follow-ups | The structure and most lines | Name, observation line and one personal line |

Then build the **bucket email template** from the model account's Email 1, with [brackets] for what changes, and a table for the chosen companies:

| Company | First contact (role; name to find) | Observation line for Email 1 | Personal line | Proof to use |
|---|---|---|---|---|

Mark every name "to verify". Never send anything: the participant checks and sends each email.

### A5. Make it a weekly habit

Give a short **weekly bucket routine** (same searches, same day each week, about 30 minutes): run the Apollo search or the saved LinkedIn search, re-run the Muse prompt, check new companies against the ICP, add the hot ones, and move "Later" companies up when a observation appears. Offer a second bucket (another observation) once the first is running.

---

## Part B: AI Lab 2, one bucket company in one go

### B1. Pick the company (one message)

> Pick one **Hot** company from your bucket (if none is Hot yet, the strongest **Warm** one: usually a strong fit with a role seen open today). If it's in your CRM, paste what you already know: past calls, proposals, why you lost last time. That's the brief's extra block.

### B2. Run the steps, compressed

Run the planner steps for this one company, in order, with **one statement per box** and one combined reply per stage (the three choices after each). Reuse everything that carries over (A4); research only what's new for this company.

| Stage | Boxes | Agent rules to follow |
|---|---|---|
| 1 | Opportunity · Relevance score · How they make money · Challenge (C) · Business Hypothesis | `agents/02c-account.md` · `agents/03-business.md` |
| 2 | Decision influencers (5) · Need and NBTN for each | `agents/04-people.md` Step 2 · `agents/05-needs.md` Step 1 |
| 3 | One decision influencer · PROFIT questions | `agents/05-needs.md` Steps 2 and 3 |
| 4 | Observation · Why-Now Hypothesis | `agents/06-why-now.md` |
| 5 | Problem · Impact · Differentiator / Solution · Proof line · Elevator pitch · Email 1 | `agents/07-pitch.md` · `agents/09-email.md` Part B |

Muse prompts only if the participant asks (`knowledge/muse-briefs.md`).

### B3. The brief

Show the result as the nine-block **Integrated Customer Intelligence Brief** (one page; this is what a rep reads in the five minutes before a call):

| Block | What's in it |
|---|---|
| Account and ICP fit | Why it fits; why us |
| Observations | Dated, with sources |
| Decision influencers | VETO, User, Gatekeeper, Coach; access |
| What we already know | From the CRM: past contacts, proposals, why we lost (or "new account") |
| Need and NBTN hypotheses | Marked not yet verified |
| UMO | To call… for… by… |
| Channel and first message | The elevator pitch and Email 1 |
| Proof to use | The closest case study |
| Sources and unknowns | What still needs checking |

### B4. Verify (the participant's job)

Give a **checklist of every fact** in the brief with its source, and ask them to tick or cross each one: names and titles (LinkedIn), observations (at the registry or ad library), numbers. Anything crossed stays a hypothesis or comes out. "How do you know that?" is the test.

Save the company as a full planner row (Accounts, Decision influencers, First contact) and the brief under "Assembled outputs".

### B5. Make it repeatable

Offer to write **standing instructions**, saved as `outputs/standing-instructions.md` in their SM3 Workshop folder (or pasted into a Claude Project's instructions if they use the Claude app), so any future account gets the same brief from just a company name:

> *You prepare one-page Integrated Customer Intelligence Briefs for my sales work, using my SM3 planner file as the model. Given a company name, research it and fill the nine blocks. Mark people's names "to verify". Give a date and a source for every observation. Write needs as hypotheses. Pick the best-matching proof from my proof bank and say why. Never invent facts or names; if unsure, say so. Plain English, in my voice.*

## Part C: lead management (sorting replies)

*When outreach works, replies pile up. AI can sort them and draft answers; a person reviews and sends every one.*

Fill the workshop's table with the participant's own lines:

| Reply type | What AI does | What you do | Time limit | CRM update |
|---|---|---|---|---|
| Interested | Flags it; drafts a reply with two meeting times | Call within the hour if you have a number; or send the reply | Within the hour | Stage: meeting requested |
| Not now | Drafts a reply agreeing a date (an MCA) | Edit and send | Same day | Follow-up date |
| Referral | Drafts a thank-you and a note to the right person, mentioning who referred you | Edit and send both | Same day | New contact added |
| Objection | Drafts an A.R.P.C. reply (Objections) | Edit and send | Same day | Objection noted |
| Unsubscribe | Nothing to send | Remove immediately; no reply | Immediately | Do not contact |

Offer to sort real replies now: "Paste any replies you've had and I'll sort them and draft answers for you to edit." Never send anything; the participant reviews and sends every reply.

## Finish

1. Save the bucket (rule, companies, status), the bucket email template, the new company's planner row and brief, the standing instructions and the lead-management table.
2. Save the planner (see "Saving the planner" in SKILL.md).
3. Sum up: how many companies are in the bucket and how many are hot, the company done in one go and how long it took, the weekly routine, and what still needs verifying.
4. Lead on: offer the other after-the-planner options in one line (cold email, practice call, Muse prompts, research at scale), then stop.
