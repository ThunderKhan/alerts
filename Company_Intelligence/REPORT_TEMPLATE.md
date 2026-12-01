# Daily report contract

Filename: reports/YYYY-MM-DD_HH-mm-ss_IST.md. Use actual Asia/Kolkata timestamp. All sample placeholders below are schema only, not real findings.

## Required sections

1. Title: Company Intelligence — YYYY-MM-DD HH:mm:ss IST.
2. Generated timestamp, coverage window, run status (complete / partial), source coverage and deduplication basis.
3. Summary: new companies, active/predictive/funding/strategic counts (sum equals new companies), updates count, remote India-confirmed/unknown/on-site counts, priority counts, urgent deadlines, important caveats.
4. Ranked company table (one row per new company, sorted by SCORING.md).
5. Numbered company evidence and contacts, matching table IDs.
6. Previously discovered companies with meaningful new signals (separate table or bullets; excluded from new-company totals).
7. Verification limitations and sources checked (include source names/URLs, failures and actual coverage; distinguish zero findings from incomplete research).

### Ranked table

| # | Company | Product / sector | Stage / size | Location / India eligibility | Category | Relevant roles / status | Latest signal / date | Score / priority | Official website / apply |
|---|---|---|---|---|---|---|---|---|---|

Use actual values; unknown or not disclosed where appropriate. For unadvertised leads, write "No relevant live internship verified" and describe relevant areas, not fictitious titles. For live roles include direct application URL and exact role title.

### Evidence and contact record (repeat per company)

- Company ID, canonical domain, official website and careers link.
- Product/sector; verified stage, headcount range, funding amount/round/date if relevant.
- Actual role(s), published compensation/duration/deadline, location, India eligibility (confirmed / unknown / not eligible), degree requirements and posting status as applicable.
- Dated evidence: fact, event date, publication date if different, exact source URL and verification date. Include relevant first-party evidence where available.
- Inference: why the company may need engineering capacity; explicitly distinguish from an actual internship.
- Technical match: factual skill/role overlap, not a personalized pitch or email draft.
- Contacts: all qualified, verified public professionals discovered under CONTACTS.md, ranked by individual relevance score. Highlight the top three for review; do not truncate the remaining qualified list. Include a compact contact table with rank, name, current role/team, score, priority, reason, public professional profile or official team URL, evidence source and verification date. Include appropriate explicitly published business/recruitment channels with provenance, never private or guessed addresses. If unavailable, state so. Record contact count and coverage limitations.
- Score components (alignment/demand/geography/feasibility/contact/recency), final score, priority and evidence confidence.
- Missing/conflicting information and any urgency.

For readability, keep entries compact, provide links instead of long quotations, and escape literal Markdown table pipes. Do not include private outreach records, personalized messages, resume edits or application submissions.

### Updates

Include canonical key, old report reference, new dated signal and source, changed opportunity status, and updated score. No duplicate new-company count.

### Zero results

For a completed scan with no qualified new companies, state "No new qualifying companies found in this run." Include coverage and any verified updates. For partial research, state the limitation rather than claiming the market had no opportunities.
