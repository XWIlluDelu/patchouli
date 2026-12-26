# Patchouli design notes

[Patchouli's philosophy](../patchouli-philosophy.md) describes the purpose of
the wiki and the principles behind it. These notes explain how the framework
supports them.

## Where decisions belong

The [agent guide](../src/patchouli/templates/vault/AGENTS.md) defines the
working relationship with the researcher and the common rules for reading,
writing and revision. [Task contracts](../src/patchouli/templates/vault/contracts)
describe the evidence and outcome appropriate to each request. A comparison
may draw on both Ask and Synthesize. Whether it deserves a page depends on
what the researcher wants and what the comparison adds.

The [style guide](../src/patchouli/templates/vault/templates/STYLE.md) shows
how to express a claim, its basis and its limits. The active perspective in
`tastes/` directs attention to particular questions. These files live in the
vault so they can evolve with research practice. `meta/feedback.md` collects
examples of friction encountered in use.

## Sources and pages

| Layer | Role |
|---|---|
| `raw/` | Original files, registered by content hash |
| `text/` | Extracted reading text with line addresses |
| `wiki/sources/` | The claims, methods and evidence of each source |
| `wiki/concepts/`, `wiki/syntheses/`, `wiki/answers/` | Knowledge shared across inquiries |
| `wiki/hubs/` | Research goals, open questions and navigation |

Each page has a unique slug. Source pages use the registered source ID.
Relative Markdown links work in ordinary viewers. Evidence lives in footnotes
on the page, so a reader can inspect both the claim and its basis in one
place. Explicit markers identify the agent's interpretations and judgments.
For a figure or table lost during extraction, a citation can point directly
to the original file.

## Checks and their limits

The CLI checks page identity, source registration, line ranges, footnote
references, quotations and the integrity of originals. A failed check blocks
logging and the Git snapshot. The agent judges whether the cited passage
actually supports the claim.

Quotation matching normalizes typography and emphasis while retaining
numbers, exponents and signs. It allows a small margin around the cited lines.
Block quotes can carry their citation on the following line. Inline checks
apply to double-quoted passages of at least 25 characters followed directly
by a citation link.

Missing summaries, weakly connected pages, missing certainty markers and
possible review needs are advisory. Making these conditions mandatory would
reward cosmetic changes. After a change, `sync` shows advice about the work
and outstanding dependency notices. `check` covers the whole vault.

## Revision and review

- `.patchouli/pages.json` tracks each page's content hash, last change,
  substantive revision and last review. A changed `## Revision notes` entry
  marks a revision. A new `reviewed` value records a review that left the
  conclusion intact.
- A revision prompts review of dependent concept, synthesis and answer pages
  (`STL001`). Dependencies come from citations, evidence footnotes and typed
  relations other than navigation. Ordinary edits neither trigger nor clear
  these notices. The agent also considers new evidence beyond existing links.
- Re-extraction aligns the old and new text and relocates citations. When
  alignment is weak or numbers and signs fail to match, a `?` suffix marks
  the anchor for repair. Even a successful relocation can change the meaning
  of the passage. The source page remains due for review (`SRC005`) until
  revised or reviewed.
- Renaming updates references by resolved path. Merging redirects links and
  keeps the old page in `.patchouli/trash/`.
- Writes to `.patchouli/sources.json` update individual entries under a lock.
  Original files are rehashed when their size or modification time changes.

## Search and inspection

`.patchouli/index.db` is a disposable SQLite index derived from the wiki
and registered sources. FTS5 ranks pages and overlapping windows of reading
text with BM25. Chinese, Japanese and Korean text uses character unigrams
and bigrams. Text hits include citable line ranges.

`patchouli query` exposes pages, links, citations and claims through read-only
SQL. The claims table covers statements identified by the page markup.
An unsupported assertion without a citation can be absent from that table.
Assessing coverage requires reading the prose.

## Origins

Patchouli draws on Karpathy's LLM Wiki pattern of preserving original
materials and maintaining a linked Markdown wiki with an agent. Earlier
Patchouli work introduced quotation checks, the distinction between errors
and advice, research perspectives, personal notes and scoped Git snapshots.
