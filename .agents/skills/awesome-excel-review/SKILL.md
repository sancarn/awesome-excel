---
name: awesome-excel-review
description: Use when asked to review, assess, or curate Awesome Excel submissions, PRs, issues, candidate resources, or existing list entries. Evaluate whether each resource earns a recommendation. Skip unrelated code reviews.
---

# Review Awesome Excel submissions

Read the current [curation guidelines](../../../CURATION.md), [submission policy](../../../CONTRIBUTION.md) and [list](../../../README.md). Apply the submission policy first, including the separate route for interactive Excel formula courses and practice tools.

Give each proposed resource its own verdict, even when a PR bundles several. Judge maintenance fixes such as broken links on correctness. A review alone does not authorise posting comments, closing PRs or merging. Follow [repository instructions](../../../AGENTS.md) for any requested posts.

## Inspect the resource

Read the submission, diff and relevant discussion. Follow the link and identify the strongest reason an Excel user might choose the resource. Check that claim directly where possible.

- For templates, trace a realistic change from input to result. Can a failed check coexist with a reassuring summary? For generators, distinguish what the website automates from what stays editable and responsive in Excel.
- For tools and data pipelines, compare a representative input and output. Check difficult cases, data provenance or workbook preservation when central to the claim.
- For teaching, identify what readers can understand or do afterwards. For art and showcases, assess the experience, craftsmanship and contribution of Excel itself.

Distinguish hands-on testing, static inspection and creator claims. State material access, cost, version or dependency limits. Keep listing corrections and implementation feedback separate from the merit decision.

## Recalibrate before deciding

After the initial assessment, **revisit every resource in the batch**, including likely exclusions. Compare each with a strong current entry serving a similar purpose and, where available, a comparable declined submission. Check the actual reasons behind past decisions. If there is no close match, use the nearest relevant workflow or native Excel alternative and explain the limits of the comparison.

For example, [ProjectEngine](../../../README.md#templates) propagates schedule changes through dependencies. The [declined month-end checklist](https://github.com/sancarn/awesome-excel/pull/27) leaves the sequence to the user and summarises manual updates. Ask what difficult work the candidate removes or what exceptional experience it delivers. A simple workbook can qualify through outstanding design or content.

Name the comparison and its decisive difference in the review. Would the same reasoning also admit an ordinary template or a previously declined utility? If so, revisit the verdict. A niche audience, free access, catalogue size, dropdowns, formulas or XLSX export alone establish no special merit. Existing entries guide judgement and can themselves fall short.

## Decide and report

- **Include** only when you can finish “An Excel user should seek this out because …” with a specific, evidenced advantage or exceptional result.
- **Request changes** when a credible standout benefit hinges on a specific fix or missing demonstration. Say exactly what would resolve the uncertainty.
- **Exclude** when the case remains ordinary even if the reported defects are fixed. Explain the decisive shortfall.

Use all six lines below for each resource. Give each criterion its own ✅ (supported), ⚠️ (limited or uncertain) or ❌ (falls short) and a concrete reason. Never total the icons. Exceptional execution can justify a familiar idea.

**Example — Exclude a PDF converter**

✅ **Purpose** — Helps analysts reuse tables from PDF reports in Excel.<br>
❌ **Reason to choose** — No demonstrated advantage over [Power Query's PDF connector](https://learn.microsoft.com/en-us/power-query/connectors/pdf).<br>
⚠️ **Quality** — The advertised limits rule out longer reports and scanned pages need OCR.<br>
⚠️ **Evidence** — The product page shows no paired PDF and workbook to check borderless table accuracy.<br>
✅ **Excel relevance** — Converts report data into editable worksheet cells.<br>
❌ **Originality** — The demonstrated workflow is already widely available.

For batch reviews, default to a table with PR or issue link, decision, short description, type and reasoning. Use one row per resource and separate the six lines with `<br>` inside the reasoning cell. Follow the user's requested format when specified.
