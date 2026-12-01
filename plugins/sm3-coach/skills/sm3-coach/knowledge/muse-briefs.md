# Writing a prompt for Muse

Muse (muse.ai) is Meta's personal AI agent. It has its own computer and browser in the cloud, so it can open websites, read pages and put results together. It can also act (send emails, use connected apps), which is why every prompt limits it to research.

You can't run Muse. You write a **ready-to-paste prompt**, filled in with the participant's details; they paste it into Muse, wait, and paste Muse's table back to you. You then check it and use it.

Why both: on research-heavy steps you do your own research **and** give a Muse prompt. Muse browses longer and deeper, so it often finds things a quick search misses. The participant compares the two and picks the best.

## The three rules that make Muse useful

Muse only knows what the prompt tells it. Without context it researches the customer's problems in general (for a developer: leakage, delays, legal disputes) instead of the problems the participant can solve (for an ads agency: leads that don't visit). And left to itself it writes long reports nobody reads. So every prompt you write must:

1. **Carry the full context.** Start with the **ABOUT US** block below, filled from the planner: what we sell, the outcome, proof, and who we sell to (the ICP). Never a one-liner.
2. **Ask only for what the participant's offer can help with.** Include a relevance rule: before adding a row, Muse asks "could our service make this better?" If not, it leaves it out, however real. Add a "How we could help" column so Muse has to show the link. Name, for this participant, the kinds of problems to leave out (for an ads agency selling to developers: construction quality, leakage, possession delays, legal disputes, unless they show how it affects getting buyers to visit and book).
3. **Ask for one short table, in the chat.** Use the **HOW TO REPLY** block: one Markdown table, a row limit, short cells, no web page, no document, no report, no introduction or summary.

Present every prompt in a single code block so it's easy to copy, with one line above it ("Paste this into Muse at muse.ai") and one line below it ("When it's done, paste the table back here").

### ABOUT US block (start of every prompt; fill from the planner)

```
ABOUT US (use this to decide what is relevant)
- Company: [company], [one line on what kind of company]
- What we sell: [What we sell box]
- The outcome we deliver: [Outcome box]
- Proof: [Proof box; unnamed if the client can't be named]
- Who we sell to: [Our ICP box]
```

### HOW TO REPLY and RULES blocks (end of every prompt, word for word)

```
HOW TO REPLY
- Reply here in the chat with ONE Markdown table only, with exactly the columns above.
- Do not create a web page, document, file or report. No introduction, no summary, no extra sections.
- Keep every cell short: under 20 words.
- After the table, at most two lines on anything you couldn't find.

RULES
- This is research only. Do not contact anyone, send any message or email, post or comment anywhere, fill in any form, or make any purchase.
- Use public pages only, unless this prompt has a LOGGED-IN JOB SEARCH section. Then follow that section exactly.
- Keep LinkedIn use light: only company pages and job listings. Do not collect personal profiles in bulk.
- For every row, give the source link. If you couldn't confirm something, write "not verified" instead of guessing.
- Prefer research reports, news, registries and the company's own pages. If a source is a blog by an agency or vendor that sells to this industry, write "(vendor)" after the link.
- Don't invent companies, names, quotes, numbers, dates or links.
```

---

## Module 2: first account list

Use for markets where Apollo is weak (local companies, registries). Fill in the brackets; remove sources that don't apply.

```
[ABOUT US block]

TASK
Build a list of companies that fit who we sell to. Leave out: [current clients, competitors, any the participant excluded].

Where to look, in this order:
1. [Public list, e.g. MahaRERA registered promoters for Pune / the MIDC directory for Chakan / an industry association member list]
2. Google Maps: search "[type of business] in [area]" and open the results
3. Each company's own website, to confirm what it does and roughly how big it is

TABLE (at most 30 rows, best fit first)
| Company | City / area | What they do | Size clue | Why it fits who we sell to | Source link |

[HOW TO REPLY and RULES blocks]
```

## Module 3A: how the model account makes money

```
[ABOUT US block]

TASK
Help me understand how this company makes money, and what it's doing now that matters for what we sell:
[Company, city]

Where to look: each company's website, its public LinkedIn company page, news from the last 12 months, [industry registry or source, e.g. MahaRERA / Naukri and LinkedIn Jobs / Google Maps], Meta Ad Library (public, no login).

TABLE (two or three rows per company)
| Company | How they make money (one line: who pays them, for what, when) | What they're doing now (launch, expansion, hiring, ads), with date | Why it matters for what we sell | Source link |

[HOW TO REPLY and RULES blocks]
```

## Module 3B: challenges they're facing (the key Muse step)

The coach must fill in the relevance rule and the "leave out" list for this participant. This is what keeps Muse on topic.

```
[ABOUT US block]

TASK
Find the real challenges that companies like [account name] ([segment] in [city or region]) are facing right now, which our service can help with. I'll use these to open conversations, so each challenge must be one we can genuinely help solve or reduce.

RELEVANCE RULE (most important)
- Before adding a row, ask: "Could [what we sell, in a few words] make this better?" If not, leave it out, even if it's a real problem.
- Leave out problems like [the coach writes these for the participant, e.g. "construction quality, leakage, possession delays, legal disputes"], unless you can show how they affect [what we help with, e.g. "getting qualified buyers to visit the site and book"]. If you include one, the "How we could help" column must explain the link.
- Customer complaints and reviews are evidence, not challenges. Turn each into the business problem it causes for the company, in the area we help with. Example: [the coach writes one for this participant, e.g. "buyers complain online about past projects → buyers hesitate to visit new launches → testimonial-led ads and landing pages with delivery proof rebuild trust before the visit"].

Where to look: industry news and reports from the last 12 months; job descriptions in this segment (what roles are measured on); reviews and forums (Google reviews, [portal reviews], Reddit, Quora, industry blogs); [account name]'s own website, ads and job posts.

TABLE (8 to 10 rows, strongest first)
| Challenge (one line, written as "Many [segment] are finding that…") | How we could help (one line) | Evidence (short) | Source link | Source type | Date | [Account name] or industry? |

Source type is one of: official or registry · research report · news · job description · interview or quote · review or forum · vendor blog. At least half the rows must come from sources that are not vendor blogs.

[HOW TO REPLY and RULES blocks]
```

**Worked example of the filled-in relevance rule** (an ads agency selling to Pune developers): *Could Google and Meta ad campaigns and landing pages make this better? Leave out construction quality, leakage, possession delays and legal disputes, unless you can show how they affect getting qualified buyers to visit and book.* With that rule, "buyers complain about leakage" becomes "online complaints about past projects make buyers hesitate to visit new launches; testimonial-led ads rebuild trust". Without it, Muse lists the leakage itself.

## Module 4: people in the buying decision

```
[ABOUT US block]

TASK
At this company, find the people most likely to be involved in choosing [a provider like us, e.g. "a digital marketing agency for project launches"]:
[Company, city]
Roles to look for: [roles from the role map, e.g. "Director or founder, Head of Sales, Head of Marketing or Digital, Pre-sales or CRM head"].

RELEVANCE RULE
- Only people whose job touches [the area we sell into, e.g. "marketing, sales and lead generation"] or who would approve buying it. Leave out other functions, however senior (for example [e.g. "construction, legal, HR, finance staff below the head of finance"]).
- If you can't find a name for a role, write the role with "not found". Never guess a name.
- If the source is more than 12 months old, write "may have changed role".

Where to look: each company's website (leadership, team, about, press pages), press releases and news that quote its people, industry award and event pages, public search results. At most 6 people per company. Business details only: no personal phone numbers, personal emails or home addresses.

TABLE (at most 6 rows per company)
| Company | Name | Designation | Which role it matches | Source link | Date of source |

[HOW TO REPLY and RULES blocks]
```

## Module 5: what this persona really needs

```
[ABOUT US block]

TASK
Find what [persona, e.g. "Heads of Sales and Marketing at mid-size residential developers in Pune and Mumbai"] really need, in their own words, that our service can help with.

RELEVANCE RULE
- Before adding a row, ask: "Could [what we sell, in a few words] help meet this need?" If not, leave it out, however real.
- Leave out needs like [the coach writes these for the participant, e.g. "construction approvals, funding, legal or land needs"].
- Complaints point to needs: [the coach writes one for this participant, e.g. "our agency sends leads but nobody visits" means "we need leads that visit the site"]. Write the need the way the persona would say it.
- The reason behind it must be the persona's real stake (their target, their boss, their reputation), not a restatement of the need.

Where to look: interviews, talks, podcasts and public LinkedIn posts by people in this role; their quotes in industry press; job descriptions for the role (what they're measured on); reviews of companies that sell [what we sell] to them; Reddit, Quora and industry blogs; industry reports from the last 12 months.

TABLE (10 rows)
| Need, in their words | The reason behind it (growth, cost, image, risk, recognition, productivity, personal achievement) | How we could help (one line) | Evidence (short) | Source link | Source type |

Source type is one of: job description · interview or quote · LinkedIn post · research report · news · review or forum · vendor blog. Agency and vendor blogs sell their own services, so at least half the rows must come from other source types, and the best evidence is the persona's own words or job description.

[HOW TO REPLY and RULES blocks]
```

## Module 6: trigger discovery for an industry (before choosing trigger types)

Use for any industry, especially one the coach doesn't know well. This prompt finds *what kinds* of triggers exist; the per-trigger prompts below then find companies showing one of them.

```
[ABOUT US block]

TASK
Find the events and signals that show a company like [account name] ([segment] in [region]) may need [what we sell] now. I'll use them to decide when to reach out.

Look for three kinds:
1. Changes we can see from outside (e.g. hiring, launches, expansion, funding, new leaders, new rules, new technology).
2. Visible gaps that our service fixes (something missing or weak that anyone can see, e.g. a slow website, weak reviews, no ads while competitors run them).
3. Industry trends or repeated pain points in this segment that make companies act.

RELEVANCE RULE
- For each row, ask: "Would this make them more likely to need [what we sell, in a few words] soon?" If not, leave it out.
- No intent data, "buying intent" scores, website-visitor data or content downloads.

Where to look: industry news and trade publications, regulators and industry associations, job posts in this segment, forums and Reddit, reviews, and websites or case studies of companies that sell [what we sell] to this segment (mark those "(vendor)").

TABLE (10 to 15 rows)
| Signal | Kind (change / gap / trend) | Why it makes them need [what we sell] | Where you can see it for many companies | Example with date | Source link |

[HOW TO REPLY and RULES blocks]
```

## Modules 6 and 12: triggers and filling the bucket, one prompt per trigger type

**One trigger type per prompt.** Each trigger lives in a different place (a registry, an ad library, job boards, news), so a combined prompt makes Muse skim all of them badly. Write a separate prompt for each trigger type the participant chose, and only for trigger types Muse can find on public pages (see the source guide below).

**Logins: only for job searches, only if the participant chooses.** For hiring triggers, **LinkedIn Jobs is the most complete and up-to-date source**, and Apollo's job postings can miss roles posted only on LinkedIn. Muse browses like a person, so it can search LinkedIn Jobs, Naukri and Indeed while signed in to the participant's own account. Rules:
- **The participant signs in themselves**, inside Muse's own browser when Muse asks. Never put a password in a prompt, and never ask for one in this chat.
- **Their own account only**, not a colleague's or a shared one.
- **Read only:** Muse searches and reads job listings. It never applies, messages, connects, follows, likes, comments, posts, downloads or changes settings.
- **Keep it light:** a normal human pace, a limited number of searches. If the site shows a warning, a CAPTCHA or a verification step, Muse stops and says so.
- Say once, in one line: *"LinkedIn can restrict accounts it thinks are automated. Keeping the search light lowers that risk. Your choice."* If they'd rather not, use the public listings, Apollo, or the "Yourself" routine.

For every other trigger, Muse uses public pages only (registries, ad libraries, news, company sites).

### Trigger source guide

| Trigger type | Best public source (no login) | Needs a login for the full picture? | Routes |
|---|---|---|---|
| New project or plant registered (e.g. MahaRERA, pollution board consents, factory licences) | The registry's public search | No | **Muse**, or yourself in 2 minutes per company |
| Launch or campaign ads running | Meta Ad Library (facebook.com/ads/library); Google Ads Transparency Center | No | **Muse** |
| Open roles / hiring for a function (e.g. hiring a sales head or sales manager) | **LinkedIn Jobs** (most up to date), then Naukri, Indeed and company careers pages | **Yes for the full picture**: LinkedIn's filters (industry, date posted, company size) work best signed in | **Muse signed in** (logged-in job search template below); **Apollo** job postings as a second check; **Yourself** on LinkedIn Jobs or Naukri |
| New marketing, sales or other function head joined | Public appointment news, press releases, the company's public LinkedIn posts | **Yes**: LinkedIn people data and "started new position" need a login | **Muse** for public news; **Yourself** on LinkedIn (or Sales Navigator alerts, if you have it); **Apollo** people search by title and time in role, if your plan shows it. Muse doesn't browse people's profiles in bulk, even signed in |
| Expansion: new city, plant, office, product line | News, press releases, company website, stock exchange filings | No | **Muse** |
| Funding, results, acquisition | News, stock exchange filings, funding databases' public pages | No | **Muse** |

### Per-trigger template

```
[ABOUT US block]

TASK
Find companies that match who we sell to and show THIS trigger in the last 90 days:
[ONE trigger, defined precisely, e.g. "a new residential project registered on MahaRERA, in Pune or Mumbai, with a registration date in the last 90 days"]

Example of the kind of company I mean: [model account], which [shows this trigger / fits who we sell to].
Find up to 25 companies with this trigger. Leave out: [model account], [current clients], [companies already in talks], and our competitors: [companies that sell what we sell, e.g. "other recruitment and staffing firms"].

WHERE TO LOOK (public pages only, no login)
[The sources for this one trigger, in order, e.g. "1. MahaRERA's public project search (maharera.maharashtra.gov.in) by district and registration date. 2. Developer websites and press releases. 3. Property news sites, only to point you to the registry entry."]

WHAT COUNTS
- [Definition and threshold, e.g. "registration date within the last 90 days" / "roles first posted 30+ days ago and still open"]
- Only this trigger. Other news doesn't count, however recent.
- No intent data, "buying intent" scores, website-visitor data or content downloads.
- Don't stretch a different event to fit. Fewer real rows are better than padded ones.

FIT CHECK
Only companies that match who we sell to: [ICP size, location and type]. Skip [e.g. "large national or listed developers with more than 10 live projects"], and skip companies that sell what we sell (our competitors).

TABLE (newest trigger first)
| Company | City | Trigger (what exactly) | Date | Size clue (does it fit who we sell to?) | Source link | Source type |

Source type is one of: official or registry (you opened the registry, ad library or company's own page) · news · listing or tracker site · vendor blog.

[HOW TO REPLY and RULES blocks]
```

Fill one copy of this template per trigger type, with that trigger's own sources from the guide. Never combine trigger types in one prompt. For hiring triggers, use the logged-in version below (or this one with public listings only, if the participant prefers no login).

### Hiring trigger, logged-in job search version

```
[ABOUT US block]

TASK
Find companies that match who we sell to and are hiring for these roles right now:
[job titles, e.g. "Head of Sales, Sales Head, VP Sales, Sales Manager, Regional Sales Manager"]
Example of the kind of company I mean: [model account], which [is hiring a sales manager in Mumbai].
Find up to 30 companies. Leave out: [model account], [current clients], [companies already in talks], and our competitors: [companies that sell what we sell, e.g. "other recruitment and staffing firms"].

LOGGED-IN JOB SEARCH
- When you open LinkedIn, ask me to sign in to my own account in your browser. I'll sign in myself. Don't ask me for my password in the chat.
- On LinkedIn Jobs, search each job title with these filters: Date posted: [past week / past month] · Location: [e.g. India, or cities] · Industry: [e.g. Computer and Network Security, Software Development] · Company size, if offered: [e.g. 201-500, 501-1,000, 1,001-5,000].
- Then repeat the same titles on Naukri and Indeed (sign in only if asked, the same way).
- Read only: search and read job listings. Never apply, message, connect, follow, like, comment, post, download or change any setting.
- Work at a normal pace, at most [20] result pages in total. If you see a warning, a CAPTCHA or a verification step, stop and tell me.

WHAT COUNTS
- A matching role posted by the company itself in the [last 30 days], still open.
- Jobs posted by recruitment agencies or staffing firms on a client's behalf don't count.
- No intent data, "buying intent" scores, website-visitor data or content downloads.

FIT CHECK
Only companies that match who we sell to: [ICP type, location and size]. Skip [e.g. "global companies with no India sales team", "companies under 50 staff"], and skip companies that sell what we sell (for a recruitment firm: any recruitment or staffing firm).

TABLE (newest posting first)
| Company | City | Job title | Posted (date or "x days ago") | Where found (LinkedIn / Naukri / Indeed / careers page) | Size clue (does it fit?) | Job link |

[HOW TO REPLY and RULES blocks]
```

---

## When Muse's results come back

1. **If Muse sent a long report, web page or file anyway:** don't ask the participant to read it. Pull out the rows you need and show them in the step's usual options table.
2. **Apply the relevance rule again yourself.** Drop rows the participant's offer can't help with. If a dropped row is a useful warning (for example heavy negative reviews of the account), keep one line about it in the research notes, not in the options.
3. **Turn complaints into the step's format** (challenge line, need statement, trigger), with "How we could help" in one line.
4. Check each row has a source link; mark rows without one "to verify". Remove duplicates. Weigh sources: research reports, news, registries and the company's own pages are strong; agency or vendor blogs are weak (their numbers sell their services). Where you have a stronger source for the same point, use yours. Flag any surprising claim you can't check (for example a rate change or a big statistic) as "to verify" rather than dropping it silently.
5. If Muse wrote an account-specific finding as an industry pattern ("Many developers are finding…"), keep the email-safe wording but mark the row as specific to the account: it's a stronger opener.
6. Merge the best into the options table, marked "from Muse", with ⭐ re-checked across both sets.
