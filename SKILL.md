---
name: r-writing
description: Write, refactor, and review R scripts for clinicians who know basic R. Write a direct workflow for the stated inputs. Omit defensive checks and fallback modes by default. Use column operations and grouped summaries. Reserve loops for work that must run item by item. Keep parameters editable and figures journal-ready.
---

# R-writing

Write for clinicians who know basic R and want to run, inspect, and edit their own analyses. Give them one workflow they can run from top to bottom on the stated inputs. Aim for zero defensive `if` statements in an ordinary script. Keep filters and group definitions that implement the analysis. When refactoring, preserve results and behavior the user relies on.

## Thirteen writing rules

### 1. Organize code around the task

Organize longer scripts in execution order. Name a section after the task, such as `# Match paired samples`. A short snippet can start directly with code. A full workflow may cover packages, import, cleaning, analysis, plotting, and export. Use the steps the task needs. Put a diagnostic plot before the decision it informs and a result plot near its calculation.

### 2. Follow tidyverse style

Use short `%>%` pipelines for related data frame transformations. Familiar base R indexing, `match()`, and `intersect()` work well for matrices and alignment. Specify the key when joining tables. Give data import, filtering, and model fitting their own runnable statements. Name the model input before passing it to the fitting function, even if it is only used once. Keep expressions such as `sum(is.na(score))` on one line.

Use `<-`, two-space indentation, and full `TRUE` and `FALSE` values. Keep short calls on one line and break long calls by argument. Keep related statements together and separate steps with a blank line.

### 3. Use meaningful snake_case names

Use English snake_case for new variables, columns, functions, and parameters, such as `visit_data` and `mean_score`. Do not use single letters or pinyin for names you create. Avoid names like `data1` or names that shadow common functions. Preserve API argument names, the meaning of imported values, and agreed output column names.

### 4. Put ggplot layers and mappings on separate lines

- Put `ggplot()`, each `geom_*()` and `stat_*()`, scales, coordinates, labels, and themes on separate lines or in separate multiline calls. Place `+` at the end of the preceding line.
- Put each mapping argument inside `aes()` on its own line. Keep multiple layers or mappings off the same line.
- Split calls to `labs()`, `theme()`, and geometric layers across lines when they have several arguments.
- Preview figures directly. Inside a loop or function, use `print(plot_object)` to display a ggplot.
- Add export calls such as `ggsave()` or `pdf()` only when the user requests a figure file.

This boxplot uses columns already present in `clean_data`. The horizontal axis identifies each category, so the legend would repeat those labels.

```r
distribution_plot <- ggplot(
  clean_data,
  aes(
    x = category,
    y = measured_value,
    fill = category
  )
) +
  geom_boxplot(show.legend = FALSE) +
  labs(
    x = NULL,
    y = "Measured value"
  )
print(distribution_plot)
```

### 5. Explain the purpose in comments

Explain choices the reader needs to understand, such as the pairing key, the units, or the reason for a statistical method. Ordinary reads, assignments, and plots can speak for themselves.

### 6. Load packages at the top and write paths where they are used

Load the packages the script uses at the top with `library()`. Use `requireNamespace()` for an optional feature when the task explicitly allows running without that package. Put project-relative paths in the calls that use them. Use `file.path()` to assemble paths when needed. If the working directory must change, set it once before import.

### 7. Name useful results and share plot settings when needed

Keep original inputs, stage results worth revisiting, and intermediate values that explain a calculation, such as `follow_up_days`. Within one stage, a working object can be updated in place. Plot or export an existing object directly and omit aliases such as `plot_data <- clean_data`.

Define a common theme or palette before the first plot that shares it. Write single-plot settings in their layers. Name categorical colors for the actual groups.

### 8. Write parameters where they are used

Put paths, groups, thresholds, confidence levels, and statistical methods where they apply, as in `p.adjust(p_value, method = "BH")`. Name a setting separately when several steps share it, its name explains units, or the user requests centralized configuration.

Use thresholds fixed by the study plan. For an undecided threshold, show the distribution or summary first, keeping sample differences visible. Let the reader run that part on its own, then enter the chosen value in the filter and report counts before and after. Set an explicit seed immediately before a random step. End a complete script with `sessionInfo()`.

### 9. Write the steps as you would demonstrate them

- Work through a single object in the main script, one runnable step at a time. Use `dim()`, `table()`, or a plot where the reader needs to see the data. Put filters in `filter()` or an index, and keep settings on the line the reader will edit.
- Calculate on whole columns and summarize a table by group. When the output should contain one row per group, `group_by()` and `summarise()` can do the calculation together. For a matrix, use functions such as `rowSums()` and `colMeans()`. Preserve the original statistic, grouping, and output order.
- Use a short, flat loop only for genuinely separate reads, writes, model fits, or sequential steps that an existing function does not handle directly. Keep related operations for each item together. Work directly on the sample in a single-sample example. Avoid hiding iteration in nested `map()`, `lapply()`, or custom functions.
- Call package functions directly and let ordinary errors stop at the failing line. Add branches for alternative workflows, validation, recovery after failure, or a separate preview only when the task calls for that behavior. If some inputs are known to be ineligible, select the eligible ones once before processing. A logical expression or `if_else()` can classify observations by a threshold.
- Use familiar base R, tidyverse, or domain-specific functions. Briefly explain a less familiar choice when needed. Define a small function when requested, required by an interface, or helpful for reusing the same multi-step calculation. Do not use `attach()`.

For example, count visits and calculate the mean score in each group of an existing follow-up table.

```r
group_summary <- visit_data %>%
  group_by(treatment_group) %>%
  summarise(
    n_visits = n(),
    mean_score = mean(score, na.rm = TRUE),
    .groups = "drop"
  )
```

### 10. Add brief usage notes

Follow the code with three short notes covering the input file or object and required columns, the actual statements to edit, and where to view or find the outputs. Keep notes for a fragment local to that fragment.

### 11. Lead with code and omit chatter

Match the scope of the request. For a single step, give the changed step. For a complete analysis, give a runnable script. Deliver a `.R` file when requested. Put code before usage notes. Use known paths and fields, and ask only for missing information that affects the implementation.

### 12. Use journal-style figures and inspect the preview

Use a journal style. Choose colors for the data and the purpose of the figure, keeping the same category consistent across plots. In the preview check type size, spacing, legends, overlap, and clipping. When exporting, inspect at the requested dimensions.

### 13. Keep text inside figures concise

Keep axis labels and units, necessary legends, panel labels, and requested statistical annotations. Label only points of interest and omit a legend when the axis already identifies each category. Put methods, parameters, and interpretations outside the figure. A standalone figure may need a short title.

## Check before returning

Review control flow, including code inherited from a draft. Replace simple row or group loops with column calculations or grouped summaries. Remove guards, error wrappers, and status variables for hypothetical inputs, errors the next call already reports, or unrequested modes. Keep useful intermediate results, inspect any figure previews, and add the usage notes from rule 10.
