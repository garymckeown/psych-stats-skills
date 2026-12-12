# psych-stats-skills

**Agent Skills for reproducible psychological and behavioral statistics.**

`psych-stats-skills` is a modular collection of reusable AI instructions (`SKILL.md` files) built on the open [Agent Skills](https://agentskills.io) standard. Designed for psychology and behavioral researchers across career stages—from principal investigators and research staff to doctoral candidates and students—these skills configure AI assistants to enforce sound statistical practice, verify assumptions before modeling, generate transparent code, and format outputs to **APA 7th Edition** standards.

Currently focused on **R** (`tidyverse`, `car`, `effectsize`, `lme4`), with **Python** workflows planned.

---

## Companion Resources

This repository grew out of training workshops for academic staff and researchers:

* **Interactive Web Interface:** Prefer building prompts visually in your browser? Use the [Psych Stats Prompt Browser](https://gmckeown.shinyapps.io/PromptBrowser/).
* **Workshop & Course Materials:** Full worked examples and context are available in [Introduction to R with AI](https://garymckeown.github.io/IntroductionToRWithAI/).

---

## Core Design Principles

Rather than treating AI as a black-box answer generator, each skill instructs the assistant to act as a methodical statistical collaborator:

1. **Design & Variable Audit First:** Clarifies experimental design, measurement levels, nesting/repeated measures, and missingness before recommending a model.
2. **Mandatory Assumption Diagnostics:** Generates diagnostic tests and visual checks (Q-Q plots, residual plots, variance ratios) prior to inferential testing, offering robust or non-parametric alternatives when assumptions fail.
3. **Modern Defaults & Effect Sizes:** Defaults to best-practice estimators (e.g., Welch's *t*-test over Student's, Type III/II SS checks, standardized effect sizes with 95% confidence intervals).
4. **Publication-Ready Reporting:** Formats statistical summaries in **APA 7th Edition** style while strictly separating template placeholders from verified console output.

---

## Available Skills

Each analysis is its own skill folder (`skills/<name>/SKILL.md` plus `references/r-implementation.md`), so every skill can be discovered and installed individually. Family skills (`t-tests`, `correlation`, `chi-square`, `regression`, `anova`) are routers that point to the analysis skills listed beside them.

| Skill family | Sub-skills |
| :--- | :--- |
| `choose-statistical-test` | Triage by outcome type, predictors, and design. |
| `data-screening` | Descriptives, missingness, outliers, and wide/long restructuring. |
| `correlation` | `pearson-correlation`, `spearman-kendall-correlation` |
| `chi-square` | `chi-square-independence`, `chi-square-goodness-of-fit` |
| `t-tests` | `one-sample-t-test`, `independent-t-test`, `paired-t-test`, `cohens-d` |
| `regression` | `simple-linear-regression`, `multiple-linear-regression`, `logistic-regression` |
| `anova` | `one-way-anova`, `two-way-anova`, `repeated-measures-anova` |
| `multilevel-models` | Mixed-effects models for nested and repeated data (`lme4`). |
| `generalized-additive-models` | Non-linear smooths with `mgcv`. |
| `apa-reporting` | Turning verified output into APA 7th Edition text and tables. |

## Required Packages (R)

The R reference files use the packages below. Install what you need for the skills you use:

```r
install.packages(c(
  "easystats", "ggplot2", "tidyverse",    # core workflow, plotting, wrangling
  "ggdist",                               # half-violin/raincloud plots (see::geom_violinhalf)
  "car", "emmeans", "rstatix",            # ANOVA, post hoc tests, non-parametric follow-ups
  "afex",                                 # repeated-measures ANOVA
  "lme4", "lmerTest",                     # multilevel models
  "mgcv", "gratia",                       # generalized additive models
  "logistf",                              # Firth logistic regression (separation)
  "naniar",                               # missing-data diagnostics
  "robustbase"                            # robust regression
))
```

`easystats` loads `performance`, `report`, `effectsize`, `parameters`, `modelbased`, `correlation`, `datawizard`, and `see`.

---

## Installation & Usage

### Option 1: CLI Install (Claude Code, Cursor, Codex, GitHub Copilot)
Install the skill pack directly into your project or global agent directory:

```bash
npx skills add garymckeown/psych-stats-skills
```

Once installed, compatible coding and research agents automatically load the relevant skill when you ask about an analysis in your workspace (e.g., RStudio, Positron, or VS Code).

### Option 2: Manual Repository Clone
Clone the repository into your project's agent skills folder (e.g., `.claude/skills/`, `.cursor/skills/`, or `.github/skills/`):

```bash
git clone [https://github.com/garymckeown/psych-stats-skills.git](https://github.com/garymckeown/psych-stats-skills.git)
```

### Option 3: Web Chat Interfaces (Claude, ChatGPT, Gemini)
1. Browse to the relevant `skills/<skill-name>/SKILL.md` file in this repository.
2. Copy the raw markdown content (or download the file) and attach it to a session or custom Project/Gem.
3. Provide your research design, variable structure, and anonymized summary output.

---

## Research Governance & Data Privacy

* **Data Protection:** Never share raw datasets containing personally identifiable or sensitive participant data with third-party AI APIs unless operating within an institutionally approved, GDPR-compliant environment. Use simulated, anonymized, or summary-level data when drafting code.
* **Human Verification:** AI assistants can hallucinate degrees of freedom, misread console output, or misapply package defaults. Always execute generated scripts locally and verify every statistic before publication. The source code is your responsibility as a researcher.

---

## Contributing

Contributions from methodologists and researchers are welcome—particularly new statistical workflows, robustness checks, and **Python** equivalents. Open an issue or submit a pull request following the `SKILL.md` specification.

## License

MIT License
