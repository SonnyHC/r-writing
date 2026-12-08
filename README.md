# R-writing

An agent skill for clinicians who know basic R and want short scripts they can run and edit one section at a time.

The 13 rules cover writing, refactoring, and reviewing R code. Use short `%>%` pipelines for steps that read clearly together. Keep variables the calculation needs and name intermediate results when they help explain a step, even if they are used only once. Write important settings directly in the calls they affect. Scripts preview figures directly and add export code only when a figure file is requested.

One-off steps stay in the main script so you can run them line by line. Work on whole columns and summarize groups together. Save loops for genuinely separate operations such as writing one file per sample. Routine scripts read the stated inputs directly. A small shared function can help when the same calculation appears in several places. The task determines the analysis method and its parameters.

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

In longer scripts, comment headings name the steps of the task. Short snippets can start directly with code. Diagnostic plots appear before the choices they guide, and result plots appear near the calculations they show. When a project is already open at its root, the script uses relative paths directly. The response starts with the code, followed by short notes on input format, parameters to edit, and outputs.

Colors and layouts follow the data and the purpose of each figure. The skill keeps necessary labels and statistical annotations while trimming repeated explanations inside plots.

## Files

- Read the full writing rules in [SKILL.md](SKILL.md).
- Find the display name, description, and default prompt in [agents/openai.yaml](agents/openai.yaml).
