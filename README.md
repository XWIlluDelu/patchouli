# Patchouli

<img src="patchouli-knowledge.png" alt="Patchouli Knowledge" width="320" align="right" />

Patchouli is a research wiki you build by talking to an agent. Bring a paper,
ask a question, or work through an idea. The agent connects what you learn
to earlier work in plain Markdown, with citations you can follow back to
the original evidence. A small CLI handles extraction, indexing and checks.

[Project philosophy](patchouli-philosophy.md) · [Design notes](docs/design.md)

<br clear="right" />

## Install

```sh
uv tool install --editable '.[pdf]'          # core + pypdf for PDFs (or: pip install -e '.[pdf]')
uv tool install --editable '.[pdf-quality]'  # instead: Docling for high-quality PDFs, tables, OCR (~5 GB)
```

The core requires Python 3.10 or later and has no external dependencies.
For PDFs, Patchouli uses Docling when available, then `pypdf` or Poppler's
`pdftotext`. It flags basic extractions for review.

## Use

```sh
patchouli init ~/research/my-wiki && cd ~/research/my-wiki
```

Start your coding agent in that directory with `AGENTS.md` as its instructions.
Here are some requests to try.

- "Our goal is to understand why X fails on long inputs."
- "I put three papers in the inbox." / "Add https://arxiv.org/pdf/…"
- "What do we know about Y? Do A and B actually disagree?"
- "Compare the methods for Z."
- "Look around and tell me what we're missing."
- "That's a good point, keep it."
- "Paper B has a v2; update things."
- "Polish my note on Q."

## Vault layout

```
inbox/      drop materials here
raw/        immutable originals          text/   line-numbered reading text (extracted)
wiki/       sources/ concepts/ syntheses/ answers/ hubs/ (overview) + index, log
notes/      your own writing (the agent only proofreads it on request)
tastes/     research lenses: mechanism, boundary, construct, evidence (set in config)
templates/  page templates and a worked example in STYLE.md
contracts/  what each kind of task should deliver
AGENTS.md   the agent's operating guide
```

## What a page looks like

In this fictional example, Study A holds out trials within a recording
session. Study B holds out entire sessions and also changes how the models
are trained.

```markdown
Study A reports lower mean squared error for M on held-out trials.[^1]
This leaves transfer to a new session open.[^2] Study B changes both
the split and the training procedure, so the comparison cannot isolate
the effect of the split.[^3]

[^1]: [study-a L10–12](../../text/study-a.md#L10-L12)
[^2]: Interpretation (high) — [study-a L10–11](../../text/study-a.md#L10-L11)
[^3]: Judgment (high) — [study-a L10–11](../../text/study-a.md#L10-L11) and [study-b L21](../../text/study-b.md#L21)
```

The first footnote cites what the study reports. The next two mark an
interpretation and a judgment across studies. See the [worked example](src/patchouli/templates/vault/templates/STYLE.md)
for the source passages. Use `patchouli read <citation-target>` to open a
cited line range in your vault.

## CLI (mostly for the agent)

| command | purpose |
|---|---|
| `init DIR` · `status` | create a vault · what's pending |
| `add [PATH\|URL…]` | register materials (default: inbox/) and extract reading text |
| `read ID [-l A-B] [-g REGEX]` | numbered reading text (also takes a citation link) |
| `search QUERY` | search pages and reading text for passages to cite |
| `query "SQL"` | read-only SQL over pages, links, citations and claims (no args: schema + examples) |
| `new TYPE NAME` | start a page from its template |
| `sync --op OP -m MSG` | check and record changes to the wiki, sources or configuration |
| `check` | inspect errors and review suggestions |
| `rename OLD NEW [--merge]` | rename a source or page, or redirect references after merging pages |
| `extract ID --force \| --from FILE.md` | re-extract, or import a better conversion (citations are carried over) |

## Tests

Run `python -m unittest discover -s tests` to check the CLI and its underlying tools.
