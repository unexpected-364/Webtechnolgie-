# Copilot / AI agent instructions — FOM LaTeX thesis template

Purpose: short, actionable guidance so an AI coding agent can be productive editing, building and debugging this LaTeX project.

- **Entry point:** `thesis_main.tex` is the single root file. Changes to structure, packages and global options belong there.
- **Content layout:** chapter files live in `kapitel/`; metadata and shared macros are under `skripte/` (notably `skripte/meta.tex`, `skripte/textcommands.tex`, `skripte/modsBiblatex*.tex`). Bibliography lives in `literatur/literatur.bib`.
- **Build flow:** compilation is performed by `lualatex` + `biber` (three `lualatex` runs). Use the provided scripts:
  - Windows: run `compile.bat` (supports an `en` argument to build the English variant).
  - macOS/Linux or WSL: run `./compile.sh` (pass `en` to produce `thesis_englisch.pdf`).
  - Container: `docker-compose up` (or `docker-compose run --service-ports fom ./compile.sh en` for English).
  - `compile.sh` calls `lualatex` and `biber` and exits non‑zero on errors — parse the `.log`/`.blg` output to locate failures.

- **Do not edit generated files:** avoid modifying `.pdf`, `.aux`, `.bbl`, `.blg`, `.log`, `.toc`, `.run.xml` etc. The scripts delete many of these files during cleanup.

- **Language / localization:** the doc toggles English via the macro `%\def\FOMEN{}` at the top of `thesis_main.tex`. Setting `\def\FOMEN{}` (uncomment) makes the English build path active. The code uses `\ifde`/`\ifen` conditionals — respect them when adding localized text.

- **Citation conventions:** the chosen citation style is controlled by `\newcommand{\citationstyle}{...}` in `thesis_main.tex` (possible values: `fom_2018`, `fom_alt`, `ieee`). BibLaTeX customizations are in `skripte/modsBiblatex2018` and `skripte/modsBiblatex` — edit those for bibliography formatting changes.

- **Quellcode & listings:** source snippets are kept in `Quellcode/`. The `listings` configuration (including a JavaScript language def) is in `thesis_main.tex` — reuse that when inserting `\lstinputlisting`.

- **PlantUML:** PlantUML is optional and disabled by default. To enable: remove the `%` before `\usepackage{plantuml}` in `thesis_main.tex`, ensure `plantuml.jar` and Graphviz are installed and environment variables are configured (see README). Agent actions that add UML should include usage notes for the user (how to install `plantuml.jar` and Graphviz).

- **Common quick fixes:**
  - If compilation fails, fetch the last `.log` and `.blg` files and surface the first non‑LaTeX warning/error. `biber` errors commonly indicate malformed `.bib` entries.
  - Avoid changing the documentclass and global geometry without checking how it affects titlepage and lists (the project relies on `scrartcl` options).

- **Operational tips for edits:**
  - Small content changes: edit chapter files under `kapitel/` and rebuild.
  - Global macros, commands and textcommands: update `skripte/meta.tex` or `skripte/textcommands.tex`.
  - Bibliography changes: update `literatur/literatur.bib` and re-run `biber` via the provided scripts.

- **CI / GitHub Actions:** the repo includes a workflow that runs the compile script. Ensure `compile.sh` is executable in git (`git update-index --chmod=+x compile.sh`) when modifying it.

- **What to mention in PR descriptions:** list which of the above you changed (e.g., `updated modsBiblatex2018 to change name order`, `added new chapter kapitel/kapitel_3/kapitel_3.tex`, `fixed biber errors in literatur/literatur.bib`) and include the command used to reproduce the PDF locally.

If any area here is unclear or you want more examples (e.g., common `biber` error messages and fixes, or a minimal PR template), tell me which part to expand.
