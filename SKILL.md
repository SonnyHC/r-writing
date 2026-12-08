---
name: r-writing
description: Write, simplify, and review R code for clinicians who know basic R. Give a small runnable example for a package operation, starting with the available object and ending at the requested result. Include batch processing and file outputs only as needed.
---

# R-writing

Write for a clinician who will run and edit the code. Identify the available input, the package call that does the work, and the requested result. Write that path first. Add only the steps it actually needs.

## Choose the scope

**One package or one step.** Use a public interface available in the target environment. Extract the result the package already returns. Before choosing a shorter return mode, check the installed help or signature and confirm its output columns and order. Do this during verification. With the input already available, start at the call, show the settings that affect the result, and stop at the requested object. This usually takes a few statements. When a user pastes a whole script to ask how one package works, show that operation alone. If a single-step example runs past a dozen lines, look for unrequested imports, QC, batching, preview switches, plots, or exports. Remove the extra work. Use length as a cue to review scope. Keep statements legible and independently runnable.

For example, given a numeric matrix `measurements` with observations in rows, this returns the first two standardized PCA score columns.

```r
pca_fit <- prcomp(measurements, center = TRUE, scale. = TRUE)
pca_scores <- pca_fit$x[, c("PC1", "PC2"), drop = FALSE]
```

**Batch or complete script.** Build on the same core calculation. If each sample needs its own fit or file operation, put the related steps in one flat loop. Reuse a fit, a key match, or a result table across outputs. In Positron, readers can usually inspect an intermediate by running through its assignment. For a new script, add a separate preview mode, recovery after a failure, or incremental saves when requested.

**Refactoring.** Reconstruct the steps from the current request's inputs and outputs. Return the specific step when that is what the user wants. When simplifying a whole script, preserve its external behavior by default, including the input population, statistical settings, key order and uniqueness, randomness, output schema, and existing preview or incremental saves. Check how a shorter interface handles missing or duplicated keys before substituting it. Compare results against the original. Old assignments, comments, and status variables are implementation details unless a caller depends on them.

## Thirteen writing rules

1. **Organize around the task.** Start short snippets directly. In a long script, use concrete comment headings such as `# Match scores to samples`. Include import, cleaning, analysis, plots, and export sections as needed.
2. **Write in execution order.** Prefer short `%>%` pipelines for related data frame transformations. Name imported data, subsets, and fits when the reader needs to inspect them. Pass a suitable existing object directly. Use `<-`, two-space indentation, and full `TRUE` and `FALSE` values. Keep short calls on one line, wrap long calls as needed, and give each statement one purpose.
3. **Use meaningful names.** Write custom names in English snake_case. Avoid single letters, pinyin, numbered aliases, and names that shadow common functions. Preserve API names, the meaning of the data, and agreed output column names.
4. **Lay out ggplot layers.** Give each layer its own line and each mapping in `aes()` its own line. Preview directly and use `print()` when drawing inside a loop. Save plots when requested.
5. **Explain decisions in comments.** Comment on the unit of analysis, a matching key, or a filter when the reason matters. Let routine statements speak for themselves.
6. **Keep dependencies and paths simple.** Load the packages used at the top. Use project-relative paths and `file.path()` for constructed names. Handle a missing optional dependency when the requested feature should work without it.
7. **Keep objects with a purpose.** Name original inputs, results needed for comparisons, and intermediates worth inspecting. Update a working object within a stage. Reuse suitable data directly, and share a theme or palette across related plots.
8. **Put settings where they are used.** State consequential parameters in the call. Apply a fixed threshold directly. When the threshold needs exploration, inspect distributions across samples and report counts before and after filtering. Set the seed before a random step. End a complete standalone script with `sessionInfo()`.
9. **Calculate on whole columns.** Use a grouped summary for a table and row or column functions for a matrix. Make join and alignment keys explicit. Ordinary scripts default to zero defensive `if` statements. Let calls report errors. Threshold-based classification is part of the calculation. Keep requested validation and omit speculative guards, fallbacks, and status machinery. Define a function for genuinely shared multi-step logic, an API requirement, or an explicit request. Do not use `attach()`.
10. **Put usage notes outside the code.** Briefly identify the input, the line to edit, and where to find the result. When the user asks for code only, give just the code.
11. **Lead with code.** Return a snippet for a step or a runnable `.R` file when requested. Keep mock data, assertions, timings, logs, and comparison runs in the verification work unless the user requests them.
12. **Design figures for journal articles.** Choose colors for the data and keep categories consistent across plots. Check type size, spacing, overlap, and clipping at preview or export size.
13. **Keep figure text brief.** Retain axis names and units, necessary legends, and statistical annotations. Put methods and interpretation outside the figure. Add selective labels or a short title when needed.

Read from the first line to the result before delivering. Remove code that supports neither the computation nor a requested output. Look first for repeated copies of a column, manual reconstruction of a package result, and wrappers around a single operation. Deliver the version requested and keep its layout easy to step through.
