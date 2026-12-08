# R-writing

An agent skill for clinicians who know basic R and want short scripts they can run and edit one section at a time.

For a question about one package, start with the object already in memory, call the package function, and extract the requested result. A clinician should be able to run those lines in Positron and see where to change a setting. For example, these two lines give the first two standardized PCA scores for each row of a numeric matrix.

```r
pca_fit <- prcomp(measurements, center = TRUE, scale. = TRUE)
pca_scores <- pca_fit$x[, c("PC1", "PC2"), drop = FALSE]
```

When the request calls for a full workflow, the 13 rules also cover batch processing, statistical settings, journal-style plots, and file outputs. A rewrite preserves the results and operating behavior the user relies on.

## Install

Place this repository in a skills directory your agent reads. For Codex setups that use `~/.codex/skills`, run the following command.

```bash
git clone https://github.com/SonnyHC/r-writing.git ~/.codex/skills/r-writing
```

## Use

Invoke the skill with a request and provide the data structure or code to work on.

```text
$r-writing Refactor this R script so I can run it section by section.
Keep the analysis unchanged and improve the plots for a journal article.
```

Short snippets start directly with code. Longer scripts use headings that name the task. Usage notes identify the input, the settings to edit, and where to find the result.

Colors and layouts follow the data and the purpose of each figure. The skill keeps necessary labels and statistical annotations while trimming repeated explanations inside plots.

## Files

- Read the full writing rules in [SKILL.md](SKILL.md).
- Find the display name, description, and default prompt in [agents/openai.yaml](agents/openai.yaml).
