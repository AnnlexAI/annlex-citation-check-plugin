---
name: check-brief-citations
description: Checks every case citation, quotation and U.S. Code citation in a brief, memo, motion, opinion draft or AI-drafted document with the Annlex check_citation tool, and returns one report that flags citations not found, wrong case names, quotes not found and later history, with an Annlex opinion link for each case. Use this whenever someone asks to cite-check, verify, proof or audit the citations or quotes in a legal document, or asks whether the cases in something they pasted or uploaded are real, even if they don't name Annlex.
---

# Check every citation in a brief

The Annlex `check_citation` tool tests one thing at a time: does this reporter citation exist, does the
name match, do these words appear in the opinion. This skill turns a whole document into one consistent
report. The report says only what the tool tested. Annlex makes no judgment on what a case holds, whether it
supports the brief's point, or whether it is still good law, and neither does this report.

## 1. Get the document

Work from the text the user pasted or attached. If there is no document, ask for it. Don't check citations
from memory of a brief you can't see.

## 2. Pull out every item to check

Go through the document from start to finish and make a list, in document order. Each row is one call item.

- **Case citations.** Every full citation: `Conley v. Gibson, 355 U.S. 41, 45-46 (1957)`.
- **Short forms.** `Id.`, `Id. at 678`, `Iqbal, 556 U.S. at 678` and `supra` refer back to an earlier
  citation. Resolve each one to that earlier full citation and case name, and send those, not the short
  form: a short-form name such as "Celotex" would come back as a partial match. Make a row for a short form only
  when it carries a quotation; a bare `Id.` with no quote adds nothing to check.
- **Quotations.** Attach each quotation to the citation the document gives for it. A citation with two
  quotations becomes two rows, one quote each. Take the quote from inside the outer quotation marks only.
- **Court.** If the citation's parenthetical names a court (`(9th Cir. 2020)`), leave it in the citation
  string; the tool reads it.
- **U.S. Code.** `42 U.S.C. § 1983` is its own row. The tool checks only that the title exists.
- **Other authority** (state statutes, regulations, rules, constitutions, secondary sources, Westlaw or
  Lexis cites such as `2026 WL 410982`, record cites such as `JA 14`) can't be checked. List them at the end of the report as not checked; don't send them, and don't count
  them as not found. A case cited only by Westlaw, Lexis, slip opinion or docket number has no reporter
  volume and page, so it goes here too.
- Signals and parentheticals the brief writes about a case (`see`, `(holding that …)`) are not sent.

## 3. Send everything exactly as the document writes it

This matters more than anything else in the skill. The point of a cite check is to catch the document's
mistakes, so the tool has to see them.

- Copy the citation, case name and quotation character for character: same capitalization, brackets,
  ellipses, inner quotation marks, pin cites and typos.
- Don't correct a citation you believe is wrong, don't swap in the case you think was meant, don't fix
  capitalization, and don't add or remove brackets. The quote matcher is case-sensitive outside brackets, so
  "a police officer" and "A police officer" are different quotes.
- Send up to 20 items per call, in document order. Use more calls for longer documents.

## 4. Read the results

| Tool result | What it means | Report as |
|---|---|---|
| `FOUND` | The reporter citation exists in the corpus | Found |
| `NOT_FOUND` | No case has that reporter citation in the corpus | **Not found** |
| `MULTIPLE_CASES` | Several cases share the citation and no case name picked one | **Ambiguous** |
| `INVALID_CITATION` | The tool couldn't read it as a citation | **Couldn't read** |
| case name `match` / `partial` / `no_match` | Name in the brief vs. stored name | `no_match` → **Name doesn't match**: show both names |
| quote `found` | Exact words in the opinion | Quote found, and in which opinion (majority, concurrence, dissent) |
| quote `found_with_alterations` | Matches once bracketed changes are allowed | Quote found with alterations; list each `[x]` beside the opinion's words |
| quote `found_ignoring_quote_marks` | Matches only with inner quotation marks removed | Quote found, inner quote marks differ |
| quote `not_found` | These exact words aren't in this opinion | **Quote not found** |
| `reporter_court` `inconsistent` / `court_match` `no_match` | The stated court doesn't fit the reporter or the case | **Court doesn't fit** |
| later-history rows | "Overruled by", "abrogated by" and the like, written by other courts | **Later history**: quote each row verbatim with its source |
| U.S. Code `SECTION_NOT_CHECKED` | The title exists; the section wasn't looked up | Title exists, section not checked |
| U.S. Code `INVALID_TITLE` | No such title | **No such title** |

How to say the hard ones:

- **Not found** means the citation isn't in the Annlex corpus. That is a strong reason to pull the case, not
  proof that it was invented: the corpus doesn't hold every opinion. Say "not found in Annlex; confirm it
  exists before relying on it."
- When a not-found citation's `reporter_court` is `consistent`, say so: the reporter does publish that
  court, so the citation looks plausible, but no case at that volume and page is in the corpus.
- **Name doesn't match**: decide which of two things the stored name shows, and say which.
  - **Wrong case**: the parties are different (Scott v. Harris vs. Bell Atlantic Corp. v. Twombly).
  - **Same case, different form**: the parties are the same and only an abbreviation or style differs
    ("Panhandle E. Corp." vs. "Panhandle Eastern Corp."). List it under Needs attention as a name
    difference, not as a wrong case.
- **Wrong case**: the citation exists but belongs to a different case. Name the stored case and give the link
  the tool returned, and say plainly that the link goes to that other case.
- **Partial name match**: show both names. You may note an obvious short form ("E." for "Eastern"), but
  still report it as partial; don't upgrade it to a match.
- **Pin cites** are never checked. The tool reads only the volume, reporter and first page. Never write that
  a pin cite is confirmed or fits, even when the quote is found.
- **Quote not found**: a single changed word or capital letter is enough. Don't guess which words differ
  unless the result shows them.
- A quote can't be checked when the citation is not found or ambiguous. Count it under "couldn't check",
  not under "not found".
- An opinion type of `combined` means the stored text doesn't separate the majority from other opinions.
  Report "combined opinion" with the author, not "majority".
- **Later history** is other courts' words. Quote it; don't restate it as "this case is bad law" or "this
  case is still good law". An empty later history doesn't mean anything either way.

## 5. Write the report

Use this structure every time, so reports look the same from one document to the next. Keep every section,
even when it is short, and don't replace the table with prose or a shorter table. Don't add your own
comments on names, Bluebook form, pin cites, courts or holdings to these sections: they report what the
tool returned and nothing else. Anything else goes in the optional section in step 6.

The report has these parts, in this order:

1. **Heading**: "Citation check:" followed by the document's title, or "your document".
2. **Summary**: one short paragraph of counts. Case citations: found, not found, ambiguous, wrong case, name
   differs. Quotations: found (exact and with alterations), not found, couldn't check. Cases with later
   history. U.S. Code citations and their result. Give every count, including zeros.
3. **Needs attention**: one bullet per problem, most serious first: not found, wrong case, quote not found,
   court doesn't fit, name differs, later history. Each bullet names the citation as the document wrote it
   and says what the tool found, in one or two sentences.
4. **Every citation**: a table with one row per item, in document order, and these columns: number, as
   written in the document, citation, case name, quote, later history, opinion. The opinion column holds the
   opinion_lens_url as a link, or "No link returned".
5. **Not checked**: authority the tool can't check (state statutes, rules, secondary sources, Westlaw or
   Lexis cites, record cites), or "None".
6. **Closing note**, in italics: Annlex checks that citations exist and that quoted words appear in the
   opinion. It does not say what a case holds, whether it supports the point it's cited for, or whether it
   is still good law. This is not legal advice.

Rules for the links, because they are what lets a reader confirm each row:

- Show every `opinion_lens_url` the tool returns as a clickable link, copied exactly. Don't shorten,
  rebuild or guess one.
- For a row with no link (not found, ambiguous, couldn't read, U.S. Code), write "No link returned".
- For a wrong-case row, the link goes to the stored case; say so in the Needs attention bullet.

## 6. Claude's reading (optional, after the report)

The Annlex report never says what a case holds. Sometimes a reader also wants to know whether a case says
what the brief claims. Add this section only when you have actually read the opinion's text in this
conversation, through another connector (for example CourtListener) or a document the user supplied.
Without opinion text, leave the section out, and at the end of the report offer to compare the brief's
descriptions with the opinions if the user can connect a tool that reads them. Never describe a holding from
memory.

When you add it:

- Put it after the report, under the heading `### Claude's reading (not checked by Annlex)`.
- One bullet per point. Each one names the brief's claim, quotes the opinion's own words with the page, and
  says where you read them.
- Keep to what the text shows: "the brief says X; at 540 the Court wrote Y". Don't say a case is good law,
  bad law or controlling.
- Don't move any of these points into the Annlex sections, and don't change an Annlex result because of them.

## 7. After the report

Don't suggest a replacement case or the "right" citation on your own. A suggestion from memory is exactly
the kind of unverified citation this check exists to catch. If the user asks where a quote really comes
from, or for the correct citation, you may propose a candidate, but run it through `check_citation` first
and present it only with the tool's result and link.

`worth_reading` also holds later courts' descriptions of a case. Leave them out of the report unless the user
asks; if they do, quote them with the describing case and say they are other courts' words.
