# Annlex Citation Check

Cite-check a whole brief, memo or AI-drafted document against the Annlex corpus of U.S. court opinions.

This plugin bundles three things:

- **The Annlex MCP connector** (no sign-in needed). Its `check_citation` tool tests
  whether a reporter citation exists, whether the case name matches, whether quoted words appear in the opinion,
  and quotes later-history parentheticals such as "overruled by" that other courts wrote. Its `search_cases` tool
  finds opinions on a point, and `find_citing_cases` lists the later opinions that cite a case.
- **The `check-brief-citations` skill.** It pulls every case citation, quotation and U.S. Code citation out of
  the document, sends each one to the connector exactly as written (errors included), and returns one report:
  a summary, a "Needs attention" list (not found, wrong case, quote not found, later history), a table of every
  citation with its Annlex opinion link, and a list of authority the tool can't check.
- **The `research-a-point` skill.** It searches the corpus for cases on a legal point, verifies each candidate
  with the connector, and lists the later opinions that cite it, quoting what those courts wrote about it.
  The report gives an Annlex opinion link for every case and says plainly that search results are nearest
  matches, not confirmed answers.

## Privacy

We do not store prompts, citation text, search terms or IP addresses. For each request we log only the tool used,
the client app, timing, result status, the IDs of the cases returned, and a one-way fingerprint of each citation
or search. These logs are deleted after 14 days. We keep only aggregate counts.

## Use

Paste or attach a document and ask, for example: "Check every citation and quote in this brief." Or ask
a research question: "Find cases on whether a forum-selection clause in a cruise ticket is enforceable."

## What it does not do

Annlex reports facts it can test mechanically. It does not say what a case holds, whether it supports the point
it's cited for, or whether it is still good law, and it is not legal advice. A citation not found in Annlex is a
reason to pull the case, not proof that it was invented.

Support, privacy policy and terms are linked from the plugin's directory listing.
