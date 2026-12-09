# A walkthrough of the code

This is a guided tour of how docpack works, for someone who has opened the
repository and wants to know where to look first. It does not cover every
file. It stops at the files that carry the design and, in each one, at the few
lines that show how it works.

Every code excerpt below is copied from the file it names, and the link takes
you to the line where it starts. `tests/test_walkthrough.py` checks each
excerpt against its file and line, so if the code moves, the test fails until
this tour is updated.

## How docpack works, in one paragraph

docpack treats a folder of Markdown documentation as data. Every page carries
front matter that follows a small content model: a title, a one-sentence
summary, one of the four Diátaxis types, an audience and a review date. The
`docpack` package validates that model, splits each page into chunks at its
headings, and packs the tree into three files for machines: `chunks.jsonl` for
a retrieval system, and `llms.txt` and `llms-full.txt` for AI assistants. A
small BM25 retriever searches the chunks, and an evaluation harness scores that
retriever against a set of real questions. The same `docs/` folder is also a
MkDocs site, and CI checks all of it on every pull request.

## The folders

```text
docs/                  the documentation, one folder per Diátaxis type
  tutorials/  how-to/  reference/  explanation/
src/docpack/           the package
  frontmatter.py       the content model and its validator
  chunk.py             heading-aware chunking
  pack.py              loading the tree and writing the three outputs
  retrieve.py          a BM25 retriever over the chunks
  evaluate.py          scoring the retriever on a golden set
  scaffold.py          `docpack new`, which writes a valid page
  cli.py               the `docpack` command
evals/golden.yaml      questions a reader would ask, and the page that answers each
mcp_server/server.py   the docs as tools for a coding agent
hooks/seo.py           a MkDocs hook that turns the summary into page metadata
scripts/               link checking, the cold start, publishing sources
tests/                 unit tests, and tests that check the docs' own claims
.github/workflows/     the checks on every pull request, and the deploy
```

The tour follows a page through the system: what it must contain, how it is
cut into chunks, how the chunks are packed, searched and scored, and how CI
keeps all of it true.

## Stop 1: a page and its content model

Open any page in `docs/`. Each one starts with front matter like this:

[`docs/how-to/add-a-page.md`, line 1](docs/how-to/add-a-page.md#L1)

```markdown
---
title: Add a page to the corpus
summary: Write a new page that passes content-model validation and CI.
diataxis: how-to
audience: contributor
updated: 2026-10-26
tags: [contributing, content-model]
---
```

These fields are not decoration. Now open `src/docpack/frontmatter.py`, which
declares what they may hold:

[`src/docpack/frontmatter.py`, line 19](src/docpack/frontmatter.py#L19)

```python
#: The four Diataxis types. Every page is exactly one of these.
DIATAXIS_TYPES = frozenset({"tutorial", "how-to", "reference", "explanation"})

#: Audiences the corpus is written for. Drives both navigation and retrieval filters.
AUDIENCES = frozenset({"new-user", "developer", "operator", "contributor"})

REQUIRED_FIELDS = ("title", "summary", "diataxis", "audience", "updated")
```

Two of the fields are closed vocabularies. That is what lets every later stage
filter on them: a retriever can return only how-to content for a "how do I"
question, because no page can call itself something else.

## Stop 2: validating a page

`parse_page`, in the same file, is the validator. The checks are short and
each error names the file:

[`src/docpack/frontmatter.py`, line 117](src/docpack/frontmatter.py#L117)

```python
    missing = [f for f in REQUIRED_FIELDS if f not in raw]
    if missing:
        raise ContentModelError(f"{source}: missing required field(s): {', '.join(missing)}")

    if raw["diataxis"] not in DIATAXIS_TYPES:
        raise ContentModelError(
            f"{source}: diataxis must be one of {sorted(DIATAXIS_TYPES)}, got {raw['diataxis']!r}"
        )
```

Notice also the doctest in its docstring. Examples in docstrings are run as
tests, so the documentation of the code cannot drift from the code.

## Stop 3: cutting a page into chunks

Open `src/docpack/chunk.py`. Its docstring states the idea: a sliding window
over characters throws away the heading that says what the text is about, so
docpack splits at headings first. The part most implementations get wrong is
here:

[`src/docpack/chunk.py`, line 92](src/docpack/chunk.py#L92)

```python
    for line in markdown.splitlines():
        if FENCE.match(line):
            in_fence = not in_fence
            current.lines.append(line)
            continue

        match = None if in_fence else HEADING.match(line)
```

A `#` comment inside a shell sample looks exactly like a heading. Tracking
whether the line is inside a code fence keeps a comment from splitting a
section in two.

Each chunk also gets an id that survives edits elsewhere on the page:

[`src/docpack/chunk.py`, line 75](src/docpack/chunk.py#L75)

```python
def _stable_id(source: str, trail: tuple[str, ...], ordinal: int) -> str:
    """Build a position-independent identifier for a chunk."""
    basis = f"{source}::{'/'.join(trail)}::{ordinal}"
    return hashlib.sha256(basis.encode()).hexdigest()[:16]
```

The id comes from the file, the heading trail and the chunk's position within
its section, not from its position in the page. Adding a section above it does
not change it, so a vector store can update one chunk instead of re-indexing
the page.

## Stop 4: packing the tree

`src/docpack/pack.py` loads the whole tree and writes the outputs. The JSONL
writer shows why the content model matters to retrieval: every chunk record
carries the page's fields, so a retriever can filter before it ranks:

[`src/docpack/pack.py`, line 105](src/docpack/pack.py#L105)

```python
            record = chunk.to_record()
            record.update(
                {
                    "title": page.meta.title,
                    "summary": page.meta.summary,
                    "diataxis": page.meta.diataxis,
                    "audience": page.meta.audience,
                    "updated": page.meta.updated.isoformat(),
                    "tags": list(page.meta.tags),
                }
            )
```

Higher in the same file, `expand_snippets` replaces include lines with the text
they include. The site build does that through a MkDocs extension; without the
same step here, every retrieval artifact would carry the include line instead
of the fact.

The command that runs all of this is `cmd_pack` in `src/docpack/cli.py`:

[`src/docpack/cli.py`, line 109](src/docpack/cli.py#L109)

```python
    args.out.mkdir(parents=True, exist_ok=True)
    (args.out / "chunks.jsonl").write_text(to_jsonl(pages), encoding="utf-8")
    (args.out / "llms.txt").write_text(
        to_llms_txt(pages, site_name=args.site_name, site_url=args.site_url,
                    tagline=args.tagline),
        encoding="utf-8",
    )
```

## Stop 5: searching the chunks

Open `src/docpack/retrieve.py`. It is a plain BM25 retriever with no
dependencies, shared by `docpack search`, the MCP server and the evaluation
harness, so the thing being scored is the thing that ships. Read the start of
`search`:

[`src/docpack/retrieve.py`, line 248](src/docpack/retrieve.py#L248)

```python
        scored: list[Hit] = []
        for doc in self._docs:
            if diataxis and doc.diataxis != diataxis:
                continue
            if audience and doc.audience != audience:
                continue
```

The filters run before any scoring. That is the payoff of Stop 1: a declared
type is a hard constraint, not a hope that the ranking noticed what kind of
page it was.

The module docstring explains why there are no embeddings: a lexical baseline
runs in CI in milliseconds and gives a number to beat before adding a vector
model.

## Stop 6: scoring the retriever

Every other check in the repository asks whether the docs are correct.
`src/docpack/evaluate.py` asks whether they answer anything. The questions live
in `evals/golden.yaml`, written the way a reader would type them:

[`evals/golden.yaml`, line 24](evals/golden.yaml#L24)

```yaml
- id: install
  question: how do I install docpack
  expect_source: tutorials/getting-started.md
  expect_diataxis: tutorial
  must_contain: ["pip install"]
  why: The first question anyone asks. Competes with every page that mentions installing.
```

`evaluate` runs each question twice, once as a reader would and once filtered
to the type the question calls for:

[`src/docpack/evaluate.py`, line 239](src/docpack/evaluate.py#L239)

```python
    for case in cases:
        hits = index.search(case.question, limit=depth)
        filtered = index.search(case.question, diataxis=case.expect_diataxis, limit=depth)
```

The gap between the two scores measures how much a query router would gain,
which the module docstring explains under "The headroom number". The report
gives hit@1, hit@3, MRR, routing and grounding, and CI fails the build if MRR
drops below a floor.

## Stop 7: the docs as tools for an agent

`mcp_server/server.py` exposes the corpus to a coding agent over the Model
Context Protocol, with three tools: `search_docs`, `get_page` and
`list_pages`. It is written to be read in one sitting. One detail shows the
care in it:

[`mcp_server/server.py`, line 126](mcp_server/server.py#L126)

```python
        if diataxis is not None and diataxis not in DIATAXIS_TYPES:
            raise ToolError(
                f"unknown diataxis type {diataxis!r}; "
                f"expected one of {', '.join(sorted(DIATAXIS_TYPES))}"
            )
```

A misspelled filter used to come back as "No matches", which an agent cannot
tell apart from a question the docs cannot answer. Now it is an error that
names the allowed values.

## Stop 8: one summary, many uses

`hooks/seo.py` is a MkDocs hook. The content model already requires a
one-sentence `summary`, and the hook writes it into each rendered page's
metadata for search engines and link previews:

[`hooks/seo.py`, line 51](hooks/seo.py#L51)

```python
    tags = [
        f'<meta property="og:type" content="article">',
        f'<meta property="og:title" content="{_esc(title)}">',
        f'<meta property="og:description" content="{_esc(summary)}">',
```

The same sentence is the `llms.txt` annotation and the retrieval snippet. One
field, written once, feeds every place a summary is needed.

## Stop 9: making the right page the easy page

`src/docpack/scaffold.py` implements `docpack new`, which writes a page with
valid front matter in the right folder. Its docstring states the argument:

[`src/docpack/scaffold.py`, line 10](src/docpack/scaffold.py#L10)

```python
So the content model ships with a generator. `docpack new` writes a page with
valid front matter and a skeleton appropriate to its Diataxis type, in the
right directory, with today's date.
```

A validator alone makes the right page mandatory. The generator makes it easy,
and CI generates one page of each type and validates it, so the two cannot
drift apart.

## Stop 10: the checks on every pull request

Open `.github/workflows/docs.yml`. The first job runs nine checks, each failing
on its own so one problem does not hide another. The retrieval check is the
unusual one:

[`.github/workflows/docs.yml`, line 40](.github/workflows/docs.yml#L40)

```yaml
      # Correctness checks above prove the docs are not broken. This one asks
      # whether they answer anything. The floor is a regression gate, not a
      # target; the real scores live in docs/explanation/evaluating-retrieval.md.
      - name: Retrieval quality
        run: docpack eval evals/golden.yaml --docs docs --fail-under 0.70
```

A second job runs `scripts/coldstart.sh`, which installs the package into an
empty virtual environment and follows the tutorial's commands in order:

[`scripts/coldstart.sh`, line 9](scripts/coldstart.sh#L9)

```bash
# It exists to catch the most common documentation failure there is: a
# quickstart that works on the author's machine because of something they
# installed months ago and forgot about.
```

## Stop 11: tests that check what the docs say

The last stop is `tests/test_published_figures.py`. Running the samples in the
docs proves they work; it does not prove the output printed beside them is
still true. This test runs the tools and compares their output with the figures
the README and the docs quote:

[`tests/test_published_figures.py`, line 11](tests/test_published_figures.py#L11)

```python
A page that quotes output makes two claims, that the command does this and that
this is what the command does, and executing the command tests only the first.
```

`tests/test_walkthrough.py` does the same for this file.

## Where to go next

- `docs/explanation/how-this-repo-works.md` explains the design decisions.
- `docs/explanation/why-heading-aware-chunking.md` is the long version of
  Stop 3.
- `docs/explanation/evaluating-retrieval.md` has the current scores and what
  they found.
- `README.md` has the quick start that the cold start tests.
