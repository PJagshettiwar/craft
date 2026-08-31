## Review Discipline

How to read, and what to say. Both halves matter: a review that reads everything costs more
than it returns, and a review that says everything gets muted.

### Investigate first, style the write-up second

**Do not load prose or output-style guidance until you start writing.** A style file read at
the top of the task shapes the search, not just the sentences. An agent that absorbed rules
about concision and report structure before it opened the first file has already decided
roughly how much it intends to find.

Measured on a 459-line PR: with a prose style loaded up front, 12 findings from 16 tool calls.
With the same style applied only at write-up, 33 findings from 37 calls. The highest-severity
bug lived in a sibling repo's spec the styled run never opened.

Investigate with no regard for how the report will read, and collect findings as raw notes —
file, symbol, problem, fix. Apply the output style once the findings are fixed and the only
remaining job is wording. If the write-up phase tempts you to drop a finding to keep the report
tight, that is the failure this rule exists to prevent: brevity governs how you write a
finding, never how hard you looked for one.

### Read budget — you are not indexing the repo

**Do not read every changed file in full.** On a ten-file change that is thousands of lines of
context to answer questions most of them don't raise.

| Read | When |
|---|---|
| diff hunks + ~40 lines of surrounding context | default, every file |
| the whole file | it is new · it is under ~150 lines · the diff changes control flow you cannot follow from the hunk |
| a file not in the diff | a symbol query or the spec told you it matters — a caller, an interface, a test |

Everything else: answer it with a symbol query or a targeted grep, not a read.

**Declare what you read in full, and why.** One line at the end of the review. A budget nobody
can audit is a preference.

### Cite as you read — there is no second pass

When you read a line you intend to cite, **capture the quote and its line number then**. Do not
plan to re-read files at the end to check citations; that doubles the cost of the entire review
to catch line drift.

If you reach the write-up without a verbatim quote for a finding, **cite the file and drop the
line number**. A finding with no line is honest. A finding with a guessed line is worse than no
finding — a wrong line number posted on a teammate's PR costs more trust than the finding was
worth.

### Sweep the class, not the line

Every Important-or-worse finding carries one extra line:

```
SWEEP: <grep pattern> → <other sites, or none>
```

A finding reported at one line when the same shape sits in three files is half done — the
siblings resurface as "new" findings next run, and the review looks non-deterministic when it
was only unsystematic. `n/a` needs the reason the shape is unique; a bare `n/a` is a skipped
sweep. Swept sites belong to their parent finding: three defects across twelve sites is three
findings, not twelve.

### Effort proportional to the change

| Size | How |
|---|---|
| < 300 lines changed | diff + targeted queries. No worktree needed. |
| 300 - 1500 | the standard path |
| > 1500 | ask the user which files matter most before starting |

A review spread evenly over 2,000 lines finds nothing. Say what you prioritised.

### Model, and when to escalate

Run on **sonnet**. The intelligence in this review comes from the project knowledge you loaded
and the queries you ran, not from the model tier.

If you identify a **probable Critical** — a security vulnerability, data-loss risk, or race
condition — state it and add:

```
ESCALATE: opus re-review of <file> — <one line on the suspected mechanism>
```

Then stop reasoning about it. Deep exploit analysis on the cheap tier produces confident
nonsense. The escalation path is what makes running on sonnet safe.

### Finding discipline — the review nobody reads is worth nothing

Teams ignore 70-90% of AI review comments. The cost is not the noise; it is that the one
finding that mattered was comment #43 and nobody got that far.

**Honour `## Review Config`.** Never review generated code, migrations, lockfiles, snapshots or
vendored paths. If the section is absent, apply the obvious defaults and say you did.

**Cap at 10 findings — after sorting by severity.** Over that, report the top 10 and one line:
`N further nits suppressed.` The cap can never suppress a Critical; if you have 11 Criticals,
report 11 and say why.

**Nits never become inline comments.** They go in one collapsed summary block. Inline threads
are for Critical and Important only.

**Tag every finding with confidence:**

- `CERTAIN` — you quoted the code that proves it
- `LIKELY` — you inferred it from strong evidence but did not fully trace it
- anything weaker → **delete it**, do not post it

**The last filter, applied to every finding before it ships:**

> Would a senior engineer on this team actually leave this comment?

If no, delete it. Reviewing is not proving you looked.
