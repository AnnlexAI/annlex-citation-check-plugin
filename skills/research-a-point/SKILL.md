---
name: research-a-point
description: Finds U.S. court opinions on a legal point with the Annlex connector, then verifies each one with check_citation and lists the later opinions that cite it with find_citing_cases, in one report with an Annlex opinion link for every case. Use this whenever someone asks for cases, authority or precedent on an issue, asks what courts have said about a question, or wants to know which later cases cite a case they found, even if they don't name Annlex.
---

# Research a point with Annlex

Three Annlex tools work in sequence. `search_cases` finds candidate opinions on a point. `check_citation`
confirms each candidate and returns later history. `find_citing_cases` lists the later opinions that cite it,
with the parentheticals those courts wrote about it. This skill runs them in that order and returns one
report.

The report shows what the tools returned. Annlex doesn't say what a case holds, whether it is on point, or
whether it is still good law, and neither does this report. Search results are nearest matches, not
confirmed answers: semantic search returns results for any query, even an off-topic one.

## 1. Pin down the question

Restate the point as one plain-language question before searching. Note any limits the user gives: a date
range, a court or jurisdiction, a party type. If the question is too vague to search ("find me good
cases"), ask one short question to narrow it. Otherwise start.

## 2. Search

- Run `search_cases` in semantic mode with the question in plain words. Ask for 10 results.
- When the point turns on a term of art or an exact phrase ("deliberate indifference", "fruit of the
  poisonous tree"), also run a keyword search with that phrase in quotation marks, and merge the two lists.
  Keep the first rank each case got.
- Use `from_year` and `to_year` when the user gave a date range. `search_cases` has no court filter. To
  narrow by court, filter the results yourself by the court each one lists, and say in the report that you
  did.
- If keyword search says the query is too broad, add words or drop the quotation marks around common words,
  and try once more.

## 3. Pick the candidates

From the merged list, keep up to five cases to check. Prefer, in this order: cases whose names or courts fit
the user's limits; then search rank; then how many opinions cite the case. Don't drop a case only because
it is old or has few citations; older cases and recent ones are often cited rarely. Say how many results you
didn't carry forward.

Pick by the metadata the tools return. You haven't read the opinions, so don't pick or skip a case because
of what you believe it holds.

## 4. Verify each candidate

Send the candidates to `check_citation` in one call, each with its citation and case name exactly as
`search_cases` returned them in the Bluebook citation field. Keep the result's status, later-history rows
and opinion link. A candidate that comes back anything other than FOUND stays in the report with that status.

- Some search results have no reporter citation, only a name, court and year, such as a recent district court
  opinion. Don't send those to `check_citation`. Report them as "no reporter citation; not checked" and still
  list their citing opinions by cluster ID.
- MULTIPLE_CASES can come back even with the case name, when the corpus holds more than one entry at that
  citation. Use the entry whose cluster ID matches the search result, report that the citation is shared,
  and carry on with that cluster ID.

## 5. List the citing opinions

For each candidate, call `find_citing_cases` with the cluster ID from the search result, direction
cited_by, order most_cited, limit 50. Add `court` when the user named a jurisdiction, and the years when they
gave a range.

Most citing opinions carry no parenthetical, and the most cited ones are often about something else
entirely, so don't just take the first five. From each result keep:

- The total.
- Up to five citing cases that have a parenthetical, preferring parentheticals whose words concern the
  user's question. Quote each verbatim with the citing case's name, court, year and link. They are other
  courts' words, not Annlex's and not yours.
- If none of the 50 has a parenthetical, list the three most cited citing cases instead and say that none
  of the listed opinions described the case in a parenthetical.
- The same case can appear twice, under two entries or two parallel citations (same name, court and year).
  List it once.

This list is not a citator. It doesn't say whether a citing court followed, distinguished or overruled the
case. A long list says nothing about whether the case is good law, and neither does a short one.

## 6. Write the report

Use this structure every time.

1. **Heading**: "Research: " followed by the question as you restated it.
2. **How the search ran**: the modes and queries used, any year or court limits, how many results came
   back and how many you carried forward.
3. **Cases**: one entry per candidate, in the order you picked them. Each entry gives:
   - The Bluebook citation, copied exactly from the tool, with its opinion_lens_url as a link.
   - Court, date, and how many opinions cite it.
   - The check_citation status, and any later-history rows quoted verbatim with their source.
   - Citing opinions: the total, and up to five citing cases, each with its link and any parenthetical
     quoted verbatim.
4. **Not carried forward**: the other search results, one line each with the link, or "None".
5. **Closing note**, in italics: These are nearest matches from the Annlex corpus, not confirmed answers. Annlex
   doesn't say what a case holds, whether it is on point, or whether it is still good law. Read the opinions
   before relying on them. This is not legal advice.

Links: show every opinion_lens_url the tools return as a clickable link, copied exactly. Don't shorten,
rebuild or guess one. For a case with no link, write "No link returned".

## 7. Claude's reading (optional, after the report)

Don't describe what a case holds from memory, and don't summarize a case from its parentheticals as if they
were its holding. If you have actually read an opinion's text in this conversation, through another connector
or a document the user supplied, you may add a section after the report, headed
`### Claude's reading (not checked by Annlex)`. Each point quotes the opinion's own words with the page and
says where you read them. Nothing in that section changes a tool result above it.

## 8. After the report

Offer, in one line, to run `find_citing_cases` again for a case the user wants to follow further, with a court
filter or the newest-first order, or to check a brief that cites these cases with the check-brief-citations
skill. Don't add cases from memory to the report. If the user names a case to add, run it through
`check_citation` first.
