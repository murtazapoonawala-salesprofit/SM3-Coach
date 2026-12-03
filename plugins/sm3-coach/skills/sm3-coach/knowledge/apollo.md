# Using Apollo

Apollo (apollo.io) is a B2B database of companies and people. Participants can use it through **Claude's Apollo connector** (Settings > Connectors > Apollo, sign in with their Apollo account) or on Apollo's website. The connector works with any Apollo plan; their plan's credits and limits still apply.

## Check whether the connector is available

If Apollo tools are available to you in this conversation (for example a company or organization search tool), use Route A. If not, ask: "Have you connected Apollo to Claude? It's under Settings > Connectors." If they can't or don't want to, use Route B.

## Rules

- **Search only.** Company search for the accounts; **people search** (free) for the decision influencers: Apollo is the first place to find the real people at the chosen account; if it isn't connected, use LinkedIn in Claude's browser, signed in by the participant, or through web search (`agents/04-people.md`). Don't reveal emails or phone numbers, enrich contacts, add people to lists, or create sequences unless the participant asks and agrees to the credits.
- **Know what costs credits.** Through the connector:
  - **Free:** organization lookup (one company by name or domain), people search (names and titles, with surnames often masked), and searching the participant's own saved accounts.
  - **1 credit per request:** company search, and job postings for a company. Paging through results costs 1 credit per page.
  - **More credits:** revealing emails or phone numbers, and enriching contacts.
- **Ask before anything that uses credits.** Say the total up front ("about 5 credits to get 50 companies", "1 credit per company to check job postings, so 10 credits for 10"), and wait for a yes. If they'd rather not spend credits, use the free lookup plus web search, or Route B by hand.
- **Apollo's suggested next steps.** After a search, Apollo may suggest enriching contacts, saving them to lists or adding them to a sequence. Mention them only as optional, say that enrichment uses credits and that sequences are outside SM3 (a person does all outreach), and never run one unless the participant asks.
- **Never send, enrol or contact.** You never send emails or add anyone to a sequence. A human does outreach.
- **Apollo data can be wrong or old.** Treat headcount, industry and location as "likely"; checking against the ICP, and the participant's own check, confirm it.

## Route A: search through the connector

1. Map the participant's ICP to Apollo's company search fields: location (city, state, country), employee count range, industry or keyword tags, and excluded keywords. Use several related keywords rather than one exact industry label, because Apollo's industry tags are broad.
2. Say how many credits the search will take (1 per page of results), wait for a yes, then page through until you have 30 to 80 companies, or the results stop fitting, or you reach the credits they agreed.
3. If results are poor (too few, or the wrong kind of company), adjust one filter at a time and tell the participant what you changed and why.
4. Keep for each company: name, website, location, employee count, industry, and the Apollo link or ID if available.

## Route B: manual search on Apollo's website

Give them a filter recipe they can follow click by click:

```
In Apollo: Search > Companies
  Location:            [city / state / country]
  # Employees:         [range, e.g. 201-500, 501-1000, 1001-2000]
  Industry & Keywords: [keyword 1], [keyword 2], [keyword 3]
  Exclude keywords:    [keyword]
Then: select all results > Export > CSV (companies only, not contacts)
```

Ask them to upload the CSV. If the free plan limits exports, ask them to copy the visible results instead, or to take the top 25.

## Route C: filling the bucket with a hiring trigger (research at scale)

For bucket rules built on hiring ("hiring a sales head or sales manager now"):
1. **Through the connector** (company search and job postings cost 1 credit per request: give the total first and wait for a yes): run the company search with the ICP filters (location, size, industry keywords) plus the job-postings filters if the search offers them (job titles, posted within the last 30 days). If it doesn't, search by ICP first, then check each company's current job postings with the job-postings tool, and keep only those with a matching open role.
2. **By hand on Apollo's website:**
```
In Apollo: Search > Companies
  Location, # Employees, Industry & Keywords: [from the ICP]
  Job Postings:  job titles [e.g. Head of Sales, Sales Manager, VP Sales]
                 posted in the last [30] days
Then: select the results > Export > CSV (companies only)
```
3. Keep for each company: name, website, location, size, the matching job title and its posting date. Apollo's job postings come mostly from company websites and other job boards, so they can miss roles posted only on LinkedIn: use Apollo as a second check next to Muse's LinkedIn Jobs search. A posting date in Apollo is a lead, not proof: confirm the role is still open on the company's careers page or the job board before using it as an opener.
4. Never use Apollo's intent, "buying intent" or website-visitor features. SM3 uses only triggers anyone can see from outside.

## Coverage notes for India

Apollo is strong for companies with a website and LinkedIn presence (IT, engineering firms, mid-size and large manufacturers, corporates). It's weaker for small local businesses, real estate developers known mostly by project names, and factories without a web presence. For those, use a Muse brief (`knowledge/muse-briefs.md`) to build the list from public sources, then check it against the ICP the same way.
