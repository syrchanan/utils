---
name: homework
description: "Create, hint and grade practice problem sets as Quarto notebooks the user fills in, with a hidden answer key the agent grades against. Default language Python; also R, Julia and OJS. Use when the user asks for homework, practice problems, exercises or a problem set on a topic, asks for a hint on one ('hint p2'), or asks to grade a set. Not for one-off questions or worked examples."
argument-hint: "<topic> [python|r|julia|ojs] [n problems] | grade [file] | hint pN"
---

# Homework

Make practice sets the user works through in their editor (source view, not visual)
and the agent grades. Two files per set: the notebook the user fills in, and a
hidden key only the agent reads. Everything in the notebook must be safe to see:
the user reads raw source, so nothing in it may give an answer away.

## Commands

- `/homework <topic> [language] [n]`: new set (default python, 3 problems)
- `hint pN`: reveal the next hint for problem N
- `grade [file] [pN]`: grade the whole set or one problem (default: newest set)
- `solution pN`: reveal the key's solution for N (only when asked in these words
  or equivalent; mark it revealed)
- `render [file]`: render to HTML
- `next set`: a new set aimed at what the last graded set showed was weak

If the user names no file, use the most recently modified set under `homework/`.

## Layout

All paths are relative to the project root (the git root, else the current folder):

- the user's notebook: `homework/<topic>/YYYY-MM-DD-<slug>.qmd`
- its hidden key, next to it: `homework/<topic>/.YYYY-MM-DD-<slug>.key.<ext>` (`.py`, `.R`, `.jl`, `.js`)
- shared render settings: `homework/_quarto.yml`
- python env, for python sets only: `homework/.venv/`

`<topic>` and `<slug>` are short kebab-case. If `.gitignore` lacks a rule for
`homework/**/.*.key.*`, mention once that `gi homework` adds one; don't edit it.

### `homework/_quarto.yml`

Create it only if missing; never overwrite or reformat it (the user may have
edited it). `freeze` only works inside a Quarto project, which is why it exists.

```yaml
project:
  type: default
format:
  html:
    embed-resources: true
    code-line-numbers: true
    code-fold: false
execute:
  freeze: true
  echo: true
  eval: true
```

## Environment

Check before writing a set; if something is missing, stop and say what to
install. Never install anything globally.

- python: `homework/.venv` via `uv venv homework/.venv`, then
  `uv pip install --python homework/.venv/bin/python jupyter ipykernel <packages the set needs>`.
  Render and grade with `homework/.venv/bin/python`; render with
  `QUARTO_PYTHON=homework/.venv/bin/python quarto render <file>`.
- r: needs `Rscript` and the `rmarkdown` and `knitr` packages.
- julia: needs `julia`; Quarto's native Julia engine (`engine: julia`).
- ojs: runs in the browser; nothing to execute locally (see Grading).

## The notebook (`.qmd`)

Front matter holds only this set's own fields; render settings come from
`_quarto.yml`. The set's fields sit under `homework:` because some names (such as
`language`) are reserved Quarto options:

```yaml
---
title: "<Topic>: <focus>"
jupyter: python3            # python only; r: `engine: knitr`; julia: `engine: julia`
homework:
  topic: <topic>
  language: python          # python | r | julia | ojs
  subskills: [<names the problems exercise>]
  level: 2                  # 0-5, the socratic-tutor scale; the set aims one above
  created: YYYY-MM-DD
  status: assigned          # assigned | graded
  score: null               # "2/3" once graded
---
```

Then a short intro (what the set covers, how to ask for hints, "run the setup cell
first"), a `setup` cell (imports and any data, labelled `#| label: setup`), and
the problems: default 3, easy to hard, independent of each other (each one is
graded with only the setup cell and its own answer).

Each problem:

````markdown
## P1 · <short title> {#p1}

<the task, in plain words>

**Contract**: define `top_k(xs: list[int], k: int) -> list[int]`, returning the
`k` largest values of `xs`, largest first. `xs` is never empty; `1 <= k <= len(xs)`.

**Example**: `top_k([4, 1, 7, 3], 2)` returns `[7, 4]`.

```{python}
#| label: p1-answer
def top_k(xs, k):
    pass  # your code here
```

_Stuck? Ask for "hint p1"._
````

Rules for the notebook:

- **The contract is the grading spec.** State exactly what the answer cell must
  leave behind: function name, parameters, types and return value; or a variable
  name and type; or the exact printed text. State the input limits the tests use.
  Tests may check only what the contract states, so if a test needs it, the
  contract says it.
- **One example, not from the tests.** It shows the shape of input and output;
  it must not be one of the test cases or reveal the method.
- **Stubs must run.** A stub returns `None`/`NULL`/`nothing` and raises nothing,
  so an unfinished set still renders. If a cell could fail on a half-written
  answer, add `#| error: true` to it.
- **No hints, method names or solution text anywhere in the file**, including
  comments, labels, titles and callouts. The only hints in the file are ones the
  user asked for (see Hints).
- Problem types, mixed across a set (mostly code):
  - code: as above
  - predict the output: show code in a non-executed block (```` ```python ````,
    no braces), answer cell `p2_answer = ""  # exact output, as a string`
  - short answer: a `**Your answer:**` line followed by an empty line to write on
  - multiple choice: `- [ ] A. ...` options; the user ticks with `[x]`; say if more
    than one may be right
- ojs sets: answer cells are `{ojs}` cells defining a named value or function.

## The key (`.<name>.key.<ext>`)

A plain script in the set's language, never a notebook. It's for the agent only:
don't open it in the user's editor, don't quote it, and don't summarize it,
except for `hint` and `solution`. Sections, per problem, marked exactly:

```python
# === P1 solution ===
def top_k(xs, k):
    return sorted(xs, reverse=True)[:k]

# === P1 tests ===
assert top_k([5, 2, 9, 1], 1) == [9], "k=1 should give just the largest"
assert top_k([3, 3, 1], 2) == [3, 3], "duplicates count separately"
assert top_k([-1, -5, -3], 3) == [-1, -3, -5], "negatives, k = len(xs)"

# === P1 hints ===
# 1. <a nudge toward the right question, naming no method>
# 2. <a more specific pointer>
# 3. <close to the answer, still not code>

# === P1 rubric ===   (prose, predict-output and multiple choice only)
# <the right answer, and what a full-credit answer must contain>
```

- Tests are plain assertions with a message that says what was checked, never
  what the answer is: python `assert`, R `stopifnot("msg" = cond)`, Julia
  `@assert cond "msg"`. 3-6 per code problem, including an edge case the contract
  allows.
- **Check the key before showing the set:** for each code problem, run setup +
  its solution + its tests; every test must pass. Then run setup + its stub +
  its tests; at least one must fail. Fix the key or the contract until both hold.
- Render the new notebook once to confirm the stubs run. Then tell the user the
  path and a one-line summary per problem. Don't open the HTML.

## Hints

On `hint pN`: give the next unrevealed hint from the key, in chat and appended to
the problem in the notebook, after its answer cell, as:

```markdown
::: {.callout-tip title="Hint 1"}
<hint text>
:::
```

Number them in order. When there are no more, say so and offer `solution pN`.

## Grading

For each problem in scope:

- code: build one temporary script (in a temp dir, not `homework/`) of the setup
  cell + the user's answer cell + the key's `PN tests`. Run it with the set's
  interpreter, using a timeout. Passed = exit 0. On failure, use the failing
  assertion's message and any error, not the expected value.
- predict-output, short answer, multiple choice: judge against the rubric.
  Be strict, as the tutor is: vague or partly right is not right.
- ojs: nothing runs locally; judge the code against the contract and solution by
  reading, and say "not executed" in the feedback.

Write the result after the answer cell (and after any hints), replacing an
earlier feedback callout for that problem if there is one:

```markdown
::: {.callout-note title="Feedback · ✓"}
<what was good, or one thing to tighten>
:::
```

or `title="Feedback · ✗"` with what failed and a question that points at the
cause. **Never write or paraphrase the solution in feedback.** Then update
`homework.status: graded` and `homework.score: "<passed>/<total>"` in the front matter, and
in chat give the score and one line per problem. Don't change the user's answer
cells.

After `solution pN`, mark that problem's feedback title `Feedback · revealed` and
leave it out of the score.

## When another skill calls this one

A caller (e.g. `socratic-tutor`) may pass topic, subskills and levels. Use them for
`subskills`/`level`, aim problems one level above, and return the notebook path
and per-problem subskill list so the caller can update its skill map after grading.
