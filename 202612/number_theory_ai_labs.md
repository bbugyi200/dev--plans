---
tier: tale
title: Report on why number theory mattered to Anthropic and OpenAI
goal:
  Publish a short, illustrated research report that explains why number theory, more
  than other branches of mathematics, became important to Anthropic and OpenAI, and that
  says plainly where the question's premise is only partly true.
size: medium
proposed_by: bbugyi200.kellys_mbp.dev-2f
proposed_with: claude/opus
bead: dev-2f
create_time: 2026-12-26 18:59:01
status: wip
---

- **BEAD:**
  [dev-2f](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2f/README.md)

# Plan: Report on why number theory mattered to Anthropic and OpenAI

This delivers task bead `dev-2f`. The research is done and recorded below. The remaining
work is to draw three figures, write one short report in the research repo, register it,
and close the bead.

## The answer the report will give

**Neither lab set out to focus on number theory. It became the branch that mattered most
because it is where the most famous open problems and the internet's encryption meet.**

The question assumes a deliberate focus. The evidence supports a narrower version:

- **OpenAI went broad first.** Number theory is 36 of its 381 published result families
  (9.4%), tied for third. The focus is recent: all five families added since December 12
  are number theory.
- **Anthropic's headline work came from one mathematician.** Levent Alpöge had wanted to
  prove the Riemann hypothesis since childhood. Anthropic's Jared Kaplan reportedly
  called the work "a personal pursuit".

Four reasons explain why it still mattered, strongest first:

| Reason                                                                                       | Special to number theory?                 | Strength of evidence                                        |
| -------------------------------------------------------------------------------------------- | ----------------------------------------- | ----------------------------------------------------------- |
| **Security.** RSA and elliptic-curve encryption rest on number theory problems.              | Yes, mostly                               | Strong for the maths; medium for the link to the labs' work |
| **Prestige.** Riemann, abc and Birch–Swinnerton-Dyer are among the best-known open problems. | Partly; Navier–Stokes and P vs NP compare | Strong                                                      |
| **Breadth.** These proofs pull in tools from many fields, so they test range.                | Partly                                    | Medium; this is an inference                                |
| **Easy to state and check.**                                                                 | No; combinatorics shares this             | Weak as a reason for number theory in particular            |

The report must also rule out two tempting explanations:

- **"Proving Riemann breaks encryption."** It does not. The proof confirms something
  cryptographers already assumed.
- **"Number theory is easier to verify by computer."** OpenAI's own data does not show
  it: 12 of 36 number theory families (33%) have a formalized main result, against 146
  of 381 (38%) overall.

## Evidence to use

Counts come from `openai/math` at commit `25d68c071b4859f800ddbe07a3d51f37830104d2`.
Open it with `sase repo open gh:openai/math -r "<reason>"` and recount before drawing.
Parse `overview.tex`: each `\cataloguesection{<subject>}{<n>}` holds
`\resultentry{<id>}` items.

**Families by subject (381):** theoretical computer science 43; combinatorics 37; number
theory 36; algebraic and complex geometry 36; probability and statistical mechanics 29;
differential geometry 29; mathematical physics 25; operator algebras 19; topology 19;
algebra 18; real and complex analysis 16; partial differential equations 16; convex and
metric geometry 15; group theory 14; dynamical systems and ergodic theory 12; functional
analysis 11; mathematical logic 6.

**Growth:** October 6 had 722 manuscripts in 372 families, 31 of them number theory
(8.3%). December 4 had 736 in 376, still 31. December 19 has 756 in 381, with 36. The
five new families (382–386) hold 20 manuscripts. The README says the model was posed
about 4,000 problems. The words "cryptography" and "cryptanalysis" appear nowhere in
`CONTENTS.md` or `overview.tex`.

**Formalized main result:** a family counts if any of its manuscripts appears in
`lean/formalization.yaml`. The README's "~42%" uses a different measure, so say so.

| Date (2026) | Event                                                                                                                                                       | Source                                                        |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Aug 10      | Claude raises a bound related to Riemann from 41.6% to 67.2%, after a staff member who is not a mathematician asked it to "take a real stab" at the problem | anthropic.com/research/riemann-zeta                           |
| Oct 6       | OpenAI releases 722 manuscripts across all subjects, including a partial Riemann result                                                                     | `openai/math`                                                 |
| Nov 20      | Alpöge announces a Riemann proof made with Claude; the Lean FRO and Mathlib Initiative confirm it on Nov 21                                                 | alpo.ge/remark.pdf; Wikipedia; University of Waterloo checks  |
| Nov 23      | Both labs publish VP ≠ VNP, a computer science result                                                                                                       | `openai/math` history; Alweiss, arXiv 2612.00126              |
| Dec 2       | US agencies call for a faster move to post-quantum encryption                                                                                               | Joint statement; CNBC                                         |
| Dec 5       | The labs jointly say they separately found weaknesses in "some of the cryptography that protects the internet"                                              | openai.com/index/joint-statement-recent-advances-cryptography |
| Dec 7       | Alpöge claims abc and more, publishing statements without proofs                                                                                            | The Decoder                                                   |
| Dec 8       | Anthropic bans using Claude to attack widely used encryption or the maths behind it                                                                         | anthropic.com/legal/aup                                       |
| Dec 12      | OpenAI adds 12 number theory manuscripts and names Alpöge's announcement in its release note                                                                | `openai/math` `history.md`                                    |
| Dec 14, 19  | OpenAI adds claimed proofs of Beal and of the Birch–Swinnerton-Dyer rank conjecture                                                                         | `openai/math` `history.md`                                    |

**Quotes worth using, each checked against its page this turn:**

- Alpöge: "This problem has been the sacred object in mathematics for me since my
  childhood" (alpo.ge/remark.pdf). He also credits OpenAI's October work for part of the
  idea, so the two labs' efforts fed each other.
- Nestor Guillen, NYU: the companies are "looting math for prizes while they're still
  worth some bragging rights" (Scientific American, Dec 12).
- Filippo Nuccio: the proof "basically contains all number theory produced in the last
  50 years" (Quanta, Nov 20).
- Quanta, Aug 3: number theory, combinatorics and graph theory "have proved more
  accessible than others to large language models".
- Frank Dickson: "The proof leaves RSA exactly as strong as it was last week"
  (Computerworld, Nov 23).
- Joint statement: "The weaknesses are in the underlying mathematics and have always
  existed."

**Encryption background:** NIST IR 8547 (final, October 2026) deprecates RSA, ECDSA,
EdDSA and Diffie-Hellman after 2030 and disallows them after 2035. RSA rests on
factoring; elliptic-curve schemes rest on the elliptic-curve discrete logarithm. The
joint statement says NIST's post-quantum standards are unaffected and "rely on different
math principles".

### Limits the report must state

- The joint statement names no algorithm and does not say the weaknesses came from
  number theory research. The elliptic-curve detail comes from unnamed sources in The
  New York Times, read here only through The Decoder and search summaries of
  BleepingComputer.
- The Kaplan remark comes from a Nature interview that would not load. Attribute it to
  secondary reports (Wikipedia, OfficeChai) and do not present it as a checked
  quotation.
- Lean confirms the formal Riemann statement. No complete human-readable proof has been
  published in a journal. OpenAI's December results are claims with partial outside
  checks.
- No source gives either lab's own reason for favouring number theory. The ranking of
  reasons is the report's inference and must be labelled that way.
- The author is a Claude model writing about Anthropic. Say so in one line.

## Figures

Build all three in a scratch directory. Save a PNG and an SVG of each beside the report
as `why_number_theory_for_ai_labs__<name>`.

1. **`fields`: "Was number theory OpenAI's focus?"** Horizontal bars for all 17
   subjects, sorted, one accent colour for number theory and grey for the rest, with
   counts on the bars. Add a small panel: 31 of 376 families through December 4, then 5
   of 5 since. Use matplotlib through `uv run --with matplotlib` and the `dataviz`
   skill.
2. **`timeline`: "How did number theory take over the headlines?"** A dated track from
   August to December with separate lanes for Anthropic, OpenAI, and government or joint
   events. Mark number theory, other maths and encryption by shape and label as well as
   colour. Same tools.
3. **`security`: "Why does number theory reach beyond maths?"** A Mermaid flowchart:
   hard number theory problems (factoring; elliptic-curve discrete logarithm) → RSA and
   elliptic-curve encryption → everyday internet security. Show the Riemann hypothesis
   as a dashed side node labelled as not breaking encryption, and post-quantum standards
   as the replacement. Use the `mermaid_diagrams` skill, embed the source in a collapsed
   block, and keep the fit scale at 75% or more.

## Report

Write `<research checkout>/$(date +%Y%m)/why_number_theory_for_ai_labs.md`, using the
path printed by `sase repo open research -r "Write this research report"`. Aim for
700–900 words outside tables, captions and sources. Order:

1. Research question and date.
2. **Answer:** two or three sentences, including the correction to the premise.
3. **Was it really a focus?** Figure 1, and how each lab got there.
4. **Why number theory mattered:** the four reasons as a table, then a short paragraph
   on each of the top two, with figures 2 and 3.
5. **What it was not:** the two ruled-out explanations.
6. **How sure is this?** The limits above, in a few bullets.
7. **Sources:** linked, with the pinned `openai/math` commit and the counting method.

Explain each maths term in a few plain words on first use. The research repo is public,
so leave out the bead, the vault, personal details and local paths.

## Steps

1. Read the bead with `sase bead read dev-2f -r "<why>"` and stop to reconcile if it has
   changed.
2. Open both repos, recount the data, and reload the joint statement, Anthropic's policy
   and `history.md` to confirm the quotes. Retry the Nature interview once.
3. Draw the figures, view each PNG, and fix any overlap or clipping.
4. Write the report, then check it as described below.
5. Register it, without `--move`:
   `sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"`.
   If this fails, report the failure and do not call the task complete.
6. Record the return, then close:
   `sase bead return dev-2f -o done -s '<summary>' -v '<how to check it>' -e research:<repo-relative-report-path>`
   and `sase bead close dev-2f --note "<what was verified>"`.
7. Finish through `/sase_final`, committing the research repo changes. Leave the
   `openai/math` checkout unmodified.

## Checks before closing

- The bars in figure 1 sum to 381, and every number in the prose matches a fresh count.
- Every quote appears on its cited page, and every image and link in the report
  resolves.
- Each figure makes sense on its own at the size it appears in the report.
- Claims by the labs read as claims, and inferences are labelled.
- `git status` in the research repo shows only the report and its figure files.
- No vault files were edited.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                          | Why                                                    | Uses |
| -------- | --------------------------------- | ------------------------------------------------------ | ---: |
| cited-by | agent:bbugyi200.kellys_mbp.dev-2f | prompt reference @plan:202612/number_theory_ai_labs.md |    1 |
| read-by  | agent:dev-2f--code                | Implement the approved number theory AI labs plan      |    1 |

<!-- sase:referenced-by:end -->
