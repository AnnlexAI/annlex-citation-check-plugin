# Annlex Citation Check

Cite-check a whole brief, memo or AI-drafted document against the Annlex corpus of U.S. court opinions.

This plugin bundles two things:

- **The Annlex MCP connector** (`https://annlex.com/mcp`, no sign-in). Its one tool, `check_citation`, tests
  whether a reporter citation exists, whether the case name matches, whether quoted words appear in the opinion,
  and quotes later-history parentheticals such as "overruled by" that other courts wrote.
- **The `check-brief-citations` skill.** It pulls every case citation, quotation and U.S. Code citation out of
  the document, sends each one to the connector exactly as written (errors included), and returns one report:
  a summary, a "Needs attention" list (not found, wrong case, quote not found, later history), a table of every
  citation with its Annlex opinion link, and a list of authority the tool can't check.

## Install

In Claude Code:

```
/plugin install annlex-citation-check --marketplace AnnlexAI/annlex-citation-check-plugin
```

## Use

Paste or attach the document and ask, for example: "Check every citation and quote in this brief."

## What it does not do

Annlex reports facts it can test mechanically. It does not say what a case holds, whether it supports the point
it's cited for, or whether it is still good law, and it is not legal advice. A citation not found in Annlex is a
reason to pull the case, not proof that it was invented.

Support: https://annlex.com/faq · Privacy: https://annlex.com/terms#privacy · Terms: https://annlex.com/terms
