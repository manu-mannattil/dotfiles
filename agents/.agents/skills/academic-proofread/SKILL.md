---
name: academic-proofread
description: >-
  Proofread academic manuscripts in LaTeX, plain text, or PDF. Use for a
  submission or revision checklist covering paper structure, math notation,
  figures and tables, grammar and style, and abbreviations. Produce a
  prioritized report or work through source edits with the author.
  Based on https://github.com/JakobThumm/proofreading, but completely
  rewritten.
---

# Academic Proofreading

## Choose the scope

Accept a manuscript path or use the current project directory when the
target is clear. Default to **report mode** and all five checks. Honor a
requested subset, including when specified by `--check`, and use
**interactive mode** when the author requests guided fixes or specifies
`--interactive`.

| #   | Check                     | ID              |
| --- | ------------------------- | --------------- |
| 1   | Paper structure           | `intro`         |
| 2   | Math symbols and notation | `math-notation` |
| 3   | Figures and tables        | `figures`       |
| 4   | Grammar and style         | `grammar`       |
| 5   | Abbreviations             | `abbrev`        |

## Establish the reading order

1. For a LaTeX directory, identify the root using the build entry point
   or the document preamble. If several manuscripts are plausible and
   context cannot disambiguate them, ask which one to review.  Follow
   the root's `\input` and `\include` chains in reading order,
   respecting active include selections. Read the preamble and any
   included macro files for definitions. Attribute findings to the
   original file and line, including when a definition or reference
   crosses file boundaries.
2. For plain text, use line numbers when stable. For PDF, use page
   numbers and section or figure identifiers. Inspect rendered
   manuscript pages when a claim depends on a figure, equation, or
   layout. State any limitations that affect verification, such as
   inaccessible figure assets or uncertain PDF extraction.
3. Run each selected check across the entire manuscript. For a revision
   against reviewer feedback, match each supplied comment to evidence in
   the manuscript and identify unresolved items. For venue-dependent
   writing preferences, follow the user's or venue's supplied rules
   first, then the manuscript's conventions. Treat checklist preferences
   as suggestions when context supports multiple choices.

If Poppler is available locally, use `pdftotext` for text extraction,
`pdfinfo` for page counts, and `pdftoppm` when manuscript pages need
rendering.

## Record findings

- [ERROR] for a clear defect, such as an unresolved reference or an
  undefined symbol that prevents interpretation.
- [WARN] for a likely problem that requires author judgment, such as an
  ambiguous claim or unexplained inconsistency.
- [INFO] for a minor improvement or a preference.

The severity on each rule is its default. Apply it when the rule fits
the manuscript type and the evidence supports the finding. The second
tag identifies how to check the rule.

- [HARD] Use a mechanical search or source inspection to verify a
  concrete feature.
- Use tool-assisted screening and interpret the results in context.
- Use semantic judgment based on the surrounding text or figure.

Use the severity in findings and scorecards. Use the method tag to guide
verification.

Record the check number, location, concise finding, a short excerpt when
available, and a concrete suggested fix. Give both locations for
conflicts. Consolidate overlapping findings under the most relevant
check. Preserve the author's meaning, qualifiers, mathematical
semantics, and reported data.

## 1. Paper structure (`intro`)

### 1.1 Abstract

- Look for the problem and its importance, the gap in prior work, the
  proposed approach, and the main result. For empirical work, look for a
  concrete number supporting the main claim. For theoretical or other
  nonempirical work, expect a precise statement of the main result
  appropriate to the paper type.
- [ERROR] A necessary element is missing. Suggest real-world relevance
  where it clarifies the motivation.
- [WARN] The order obscures how the gap, approach, and result connect.

### 1.2 Introduction and roadmap

- [ERROR] The introduction gives no concrete contributions. A list or
  equivalent explicit prose can serve this purpose.
- [WARN] The introduction leaves the research gap, approach, or novelty
  unclear.
- [INFO] The order of motivation, prior work, gap, approach, and
  contributions impairs comprehension.
- [INFO] An optional roadmap would help, or an existing one needs a
  clearer transition.
- [ERROR] A roadmap names or numbers a section incorrectly.
- [WARN] A roadmap omits major sections or uses future tense where
  present would read better.

### 1.3 Problem statement and related work

- [ERROR] A dedicated problem statement conflates the objective,
  assumptions, or constraints with the proposed solution.
- [WARN] Implementation details obscure the problem statement.
- [ERROR] The related work's organization obscures comparisons.  Check
  for coherent categories and topic sentences. Suggest thematic grouping
  where chronology causes the problem.
- [WARN] The related work lacks a clear final gap statement.
- [ERROR] Extended description or evaluation of the proposed method
  obscures the review of prior work. Suggest moving it to the approach
  or results.

### 1.4 Experiments and conclusions

- [WARN] Applicable hypotheses or evaluation questions are absent before
  results, or the conclusion generalizes beyond the experimental
  settings.
- [WARN] The conclusion omits the distinctive features, the key result
  or representative number where applicable, or an evidence-based
  interpretation of comparisons to prior work.
- [INFO] The conclusion introduces new material the body should discuss.
  Flag unsupported substantive claims under quantitative and strong
  claims.

### 1.5 Motivation across sections

- [ERROR] Methods or results rely on high-level motivation that the
  introduction omits, or repeated problem motivation obscures the
  method.
- [WARN] Transitions repeatedly restate the literature gap. Allow brief
  back-references and local reasons for a methodological or experimental
  choice.

## 2. Math symbols and notation (`math-notation`)

### 2.1 Inventory and first use

- Scan inline and displayed math, including `$...$`, `$$...$$`,
  `\(...\)`, `\[...\]`, and equation, align, gather, and multline
  environments and their starred forms. Track semantic symbols,
  decorated forms, named operators, and indexes. Exclude syntax and
  account for standard notation and locally bound variables.
- [ERROR] A needed symbol definition is missing or materially delayed.
  Accept an unambiguous definition in preceding prose, the same passage,
  or a following `where` clause. Captions may define their own symbols.
  Review caption-only ambiguities under Check 3.
- [WARN] A definition is unused. [INFO] Moving a valid post-equation
  definition earlier would improve readability.
- [ERROR] A semantic subscript or superscript lacks a meaning, range, or
  binding needed to interpret it. Distinguish indexes from fixed labels
  such as `\text{ref}`.
- [WARN] Index reuse across scopes is ambiguous, or a one-off index adds
  unnecessary complexity.

### 2.2 Symbol consistency and math mode

- [ERROR] The same symbol has conflicting definitions in the same scope.
  Compare sections and appendices, respecting explicit scopes and local
  dummy variables.
- [WARN] Use conflicts with a definition, unexplained symbols or terms
  seem synonymous, or accents or font decorations have inconsistent
  meanings or are missing where needed.
- [ERROR] A bare letter in LaTeX prose clearly has a mathematical
  meaning and needs math mode. [ERROR] [HARD] An unambiguous expression
  such as `x_i` is outside math mode.

### 2.3 Equation flow and references

- [ERROR] A sentence begins with an inline or displayed equation. Begin
  the sentence with prose that introduces the equation. [HARD]
- [ERROR] A displayed equation breaks the grammatical flow of its
  sentence.
- [ERROR] A displayed equation lacks punctuation required by the
  sentence.
- [WARN] A forward equation reference makes the exposition hard to
  follow.
- [WARN] [HARD] An equation number is hardcoded where a symbolic
  reference such as `\eqref{label}` would work.
- [INFO] [HARD] A numbered equation or label is unused. Account for
  custom reference macros before suggesting removal.
- [ERROR] Function arity changes without explanation. [WARN] Arguments
  appear in a different order. Check for overloading, defaults, and
  explained notation changes.

### 2.4 Scalar, vector, matrix, and set conventions

First infer types from definitions and explicit domains. For example,
`\mathbb{R}`, `\mathbb{R}^n`, and `\mathbb{R}^{m \times n}` suggest
scalar, vector, and matrix respectively. Set literals and inclusion
relations provide set evidence. Index shapes and symbol formatting
provide clues of lower confidence.

| Convention | Scalar | Vector           | Matrix           | Set              |
| ---------- | ------ | ---------------- | ---------------- | ---------------- |
| A          | `x`    | `\boldsymbol{x}` | `\boldsymbol{X}` | `\mathcal{X}`    |
| B          | `x`    | `x`              | `X`              | `\boldsymbol{X}` |
| C          | `x`    | `\mathbf{x}`     | `\mathbf{X}`     | `\mathcal{X}`    |

- State the detected convention at the top of the check. Use the
  best-supported convention, including a documented alternative.
- [WARN] Evidence is mixed or insufficient. Give examples and make only
  tentative suggestions based on the strongest pattern.
- [ERROR] Styling for a known vector, matrix, or set clearly conflicts
  with the established convention. [WARN] A scalar's styling is
  misleading or calligraphic and bold set notation are mixed without a
  clear distinction.
- [WARN] A symbol of uncertain type looks inconsistent with peers of its
  probable type.
- [ERROR] [HARD] Two bolding commands style symbols of the same type
  inconsistently. Check whether a semantic distinction or font
  limitation explains the variation.

### 2.5 Mathematical typography and clarity

- [WARN] [HARD] Suggest transpose notation for real-vector inner
  products when the paper uses that convention. Preserve complex
  conjugation and the semantics of the inner product.
- [ERROR] [HARD] Formula typography obscures the intended meaning, such
  as unpackaged prose words that need `\text{}` or `\mathrm{}`, Greek
  letters that fail to render bold, or an accent whose scope should be
  only the base symbol as in `\hat{f}(x)`. Confirm adjacent letters are
  intended as a word before flagging them.
- [ERROR] [HARD] An inline `\frac{...}{...}` conflicts with the venue's
  style. [WARN] An inline fraction is hard to read. Suggest a slash for a
  simple ratio or display math for a more complex expression.
- [WARN] Dot notation would make time derivatives clearer and more
  consistent, or blackboard bold conflicts with an established
  convention. Recognize common blackboard-bold number sets, expectation,
  and indicator operators.
- [WARN] A derivation skips an explanation needed to follow it.  Suggest
  a cited rule, equation reference, or brief annotation.
- [ERROR] [HARD] A malformed quantifier leaves its variable or domain
  unclear.
- [ERROR] Related discrete and continuous time notation lacks a
  necessary explanation.
- [WARN] The same operation, quantity, or index role is expressed
  inconsistently. Treat equivalent LaTeX forms such as `x_i^j` and
  `x^j_i` as the same rendered notation.

### 2.6 Custom commands

- Inventory math definitions in the preamble and included macro files,
  including `\newcommand`, `\renewcommand`, `\providecommand`,
  `\DeclareMathOperator`, and `\DeclarePairedDelimiter`. Match
  expansions in context, accounting for arguments, scope, and
  redefinitions.
- [WARN] [HARD] An existing command is written out, and substitution
  would preserve the meaning.
- [INFO] A complex expression with an index or exponent plus a
  decoration or text label occurs at least three times and a new macro
  would improve maintenance. Suggest an unused command name and
  definition, for example `\newcommand{\rhumj}{r_{\text{hum}}^j}`.

## 3. Figures and tables (`figures`)

Match labels in figure and table environments, including starred
variants, to body references such as `\ref`, `\cref`, `\Cref`, and
`\autoref`. Check grouped labels and local reference macros.

- [ERROR] [HARD] A caption leaves a labeled panel unexplained. A range
  such as (c)–(f) can describe panels together.
- [ERROR] [HARD] A label fails to resolve, a float lacks a body
  reference, or a number is hardcoded where a symbolic reference is
  needed.
- [ERROR] A float refers to itself in its caption and lacks a reference
  from the body, or a fragment such as “Results” replaces an informative
  caption.
- [ERROR] A necessary visual encoding is unexplained in both the legend
  and the caption.
- [WARN] A caption gives too little context, the surrounding text only
  points to the figure or table, or related figures need a
  cross-reference to clarify a shared element.
- [WARN] A caption uses an undefined abbreviation or math symbol.  Check
  for a definition within the caption or earlier in the manuscript.
- [ERROR] [HARD] A caption lacks punctuation required by the venue or
  manuscript convention.
- [WARN] Figure fonts are inconsistent, hard to read, or conflict with
  the style guide.  Suggest sans-serif where it improves legibility or
  meets the guide.
- [WARN] An avoidable raster export impairs a plot or diagram, or a
  rendered float appears inconveniently far from its first reference.
  Photos and other naturally raster artwork can remain raster.

## 4. Grammar and style (`grammar`)

### 4.1 Voice, tense, and punctuation

- [ERROR] [HARD] Singular “I” conflicts with authorship or venue rules.
- [WARN] Passive voice obscures who did the work. [INFO] “We” makes a
  fixed property sound like a procedural step. Passive can suit setups
  and descriptions with no relevant actor.
- [WARN] A tense shift changes meaning or creates inconsistency.
  Methods may use past tense. Related work can use past for a completed
  study, present for an assessment, and present perfect for ongoing
  relevance.
- [ERROR] Tense misstates what the paper, a figure, or a table shows.
  Use present tense for descriptions of the material the reader is
  viewing.
- [INFO] [HARD] Report the detected English variant, if identifiable.
  [ERROR] [HARD] Spellings mix variants without justification. Use
  signals such as behavior/behaviour, center/centre, analyze/analyse,
  and modeled/modelled. Respect house-style variations, quotations, and
  names.
- [ERROR] A missing serial comma conflicts with the applicable style.
  [ERROR] [HARD] Punctuation after “i.e.” or “e.g.” conflicts with that
  style.
- [WARN] Punctuation obscures whether a “which” clause is restrictive.
  Use a comma before a nonrestrictive clause and leave a restrictive
  clause unseparated.

### 4.2 Word choice and claims

- [WARN] An intensifier is vague or a simpler word would be clearer.
  Review “very,” “quite,” “rather,” “utilize,” “emerges,” “pioneered,”
  “encompass,” “poised to become,” “paramount,” “harbor,” and “foster”
  in context.
- [WARN] A technical word choice is imprecise. Consider “computation”
  for algorithmic processing, “provided” for adjectival “given,”
  “yields” or “provides” for “gives,” and a specific term such as
  “time-varying” for ambiguous “dynamic.” Preserve conditional “Given
  ...” constructions. Use “formal safety guarantee” or “provably safe”
  only when established by the paper. Use “extend” or “incorporate” for
  changes that preserve the original definition. Use “use case” as a
  standalone noun and consider “computationally expensive” where
  resource cost is the point.
- [INFO] An “of” phrase would clarify an inanimate possessive. Use
  [WARN] if the wording makes a technical relationship ambiguous.
- [WARN] Comparative or superlative claims exceed the evidence or need a
  number or precise cross-reference.
- [WARN] A state-of-the-art claim lacks a meaningful comparison or
  citation.
- [WARN] [HARD] Search strong terms such as “prove,” “guarantee,”
  “ensure,” “verify,” “cannot,” and “impossible.” Confirm whether the
  specific claim lacks needed evidence. Preserve the distinction between
  empirical evidence, a formal guarantee, and statistical significance.
- [INFO] The paper overstates the importance of a mathematically
  immediate result.

### 4.3 Hyphenation and economy

- [WARN] Compound modifiers or algorithm names are hyphenated
  inconsistently. Review examples such as “safety-critical,”
  “real-world,” “long-horizon,” “state-of-the-art,” “high-frequency,”
  “data-driven,” “end-to-end,” “high-dimensional,” “long-term,” and
  “short-term.” Account for position and established spellings,
  including algorithm names such as “soft actor-critic.” [INFO] A
  standalone compound has an unnecessary hyphen.
- [INFO] [HARD] “Note that” is used more than once in a section. Check
  each use for a useful emphasis.
- [INFO] A boilerplate ending adds no content.
- [WARN] Adjacent passages repeat an idea, a caption repeats nearby
  text, or prose repeats table values without interpreting them.
- [WARN] Enumeration markers such as “First,” “Second,” and “Third” are
  too far apart to follow. Suggest headings or a list.

## 5. Abbreviations (`abbrev`)

- Inventory abbreviations in the abstract and body separately. Include
  forms with digits or mixed case such as `DoF` and LaTeX acronym
  definitions or commands such as `\newacronym`, `\ac`, `\acp`, `\acf`,
  `\acl`, and `\acs`. Determine what the command actually prints on
  first use. Exclude math symbols and established terms exempted by the
  venue.
- [ERROR] An abbreviation lacks a first-use definition. Check
  independently in the abstract and body. [ERROR] [HARD] An abbreviation
  occurs in a heading before its body definition or is defined multiple
  times in the same part.
- [INFO] An introduction departs from “full term (ABBR)” without a venue
  or clarity reason.
- [WARN] An abbreviation serves no later use, or the prose switches back
  to the full term without a reason. Allow independent captions and uses
  that improve clarity.
- [ERROR] The article `a` or `an` conflicts with pronunciation.  For
  letter-by-letter readings, A, E, F, H, I, L, M, N, O, R, S, and X
  normally begin with a vowel sound. For acronyms pronounced as words,
  use that pronunciation. Note uncertainty when several readings are
  plausible.
- [ERROR] [HARD] An apostrophe forms a plural, as in `NN's` instead of
  `NNs`.  [WARN] The prose returns to the full-term plural without a
  reason.

## Report mode

Keep manuscript files read-only. Produce a standalone LaTeX report with
the paper title, review date, and source path, followed by:

1. A scorecard in the order of the check table, with one row per
   selected check and columns for Errors, Warnings, Info, and Total.
   State when input limitations prevented part of a check. Count each
   finding once.
2. An overall assessment of two to four sentences, followed by up to six
   prioritized issues. List three to six if enough warrant that
   priority. Include the severity and check number for each.
3. One section per selected check with a short summary and findings
   sorted by severity, then document order. Use “No issues found” only
   for a completed check with no findings. Include the detected math
   notation or English variant in the relevant section when applicable.

```text
[WARN] Check 1.4 | experiments.tex:42
The conclusion generalizes to settings beyond the reported evaluation.
Excerpt: “works in any environment”
Suggestion: Limit the claim to the evaluated settings.
```

Keep excerpts brief, typically within 80 characters. For issues spanning
multiple locations, cite the relevant locations together. Use a writable
output directory and a distinct report filename to avoid overwriting
manuscript or existing report files. Escape manuscript-derived text and
paths for LaTeX, and preserve notation in excerpts with a verbatim
representation where practical.

### LaTeX formatting rules

- [HARD] Generate a full `article` document with its own preamble and
  use only the packages needed to render it.
- [HARD] Only use ASCII.  Replace Unicode glyphs by their LaTeX
  equivalents, e.g., `é` with `\'{e}`.
- [HARD] Use `$...$` for inline math and write longer equations directly
  in the `.tex` file using `\begin{equation}` and `\end{equation}`.

Compile the generated `.tex` report from its output directory. For a
PDFLaTeX-compatible report named `proofreading-report.tex`, run:

```bash
latexmk -norc -pdf -interaction=nonstopmode proofreading-report.tex
```

Confirm the build succeeds, then extract the PDF text with `pdftotext`
or an equivalent tool. Check that the scorecard, assessment, and all
selected check sections are present and that the finding counts match
the LaTeX source. These checks are sufficient for routine delivery.
Inspect the generated report's visual layout only when the user asks.

## Interactive mode

Collect all findings from the selected checks first. Present one issue
at a time in check order, then by severity and document order. Include
the location, context, and proposed edit. Offer **Apply**, **Edit** (the
author supplies wording), **Skip**, or
**Quit and show unresolved findings**. Pause for the author's choice.

Before an approved edit, re-read the current location and verify that it
matches the approved context. If it changed, present the updated issue
for confirmation. Use the available file-editing tools for writable
source and apply only the approved change. Confirm the location of each
completed edit. For a read-only input or a PDF without editable source,
offer the proposed change and leave the issue unresolved until it can be
applied.

At the end, give separate counts for fixed, skipped, and still-pending
issues. Include skipped and pending issues in the remaining findings.
Present them in report order and use the report format when requested or
when the author quits.
