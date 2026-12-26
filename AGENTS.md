# AGENTS.md

## 1. Project Context

Project 02 — The Missing Trophy (Дело о пропавшем кубке).

This is an educational AI Engineering project focused on Retrieval-Augmented Generation (RAG), evidence retrieval, temporal filtering, grounded generation, citation validation, and RAG evaluation.

The primary deliverable is `detective.ipynb`, completed according to the official project specification.

The developer is an experienced Data Analytics Software Engineer learning Python and AI Engineering. Prioritize correctness, simplicity, readability, and educational value.

## 2. Source of Truth

Follow the requirements in this order:

1. Official project specification.
2. Instructions and function contracts in `detective.ipynb`.
3. Existing project validation checks.
4. This AGENTS.md file.
5. Task-specific user instructions.

If requirements conflict or are ambiguous, report the conflict before making changes.

Do not invent requirements, business rules, evidence, or expected results.

## 3. Technical Environment

- Operating system: Windows.
- Shell: PowerShell.
- IDE: Visual Studio Code.
- Python: 3.12.10.
- Dependency management: uv.
- Virtual environment: `.venv`.
- Primary implementation: Jupyter Notebook.
- Initial LLM backend: preview.
- Candidate local LLM backend: Ollama.
- Candidate local model: qwen3.5:4b.

Use the existing project environment.

Do not introduce new dependencies, frameworks, or infrastructure without explicit approval.

Prefer commands executed through `uv run`.

## 4. Protected Files and Data Integrity

Treat the entire `data/` directory as immutable.

Never:

- Modify, delete, rename, or regenerate source data.
- Change source document contents.
- Change file encodings or line endings.
- Modify manifests, catalogs, OCR results, or embeddings.
- Replace original evidence.
- Modify provided validation checks to make an implementation pass.
- Modify provided folded or protected notebook code.
- Fabricate notebook outputs or experiment results.

Preserve source data byte-for-byte.

Do not change `.gitattributes`, `.gitignore`, `pyproject.toml`, `uv.lock`, or `.python-version` without explicit approval.

## 5. Temporal Data Leakage Prevention

The investigation contains evidence available at different points in time.

Strictly respect the chronological investigation workflow.

Until the user explicitly authorizes the noon investigation stage:

- Do not read or analyze the contents of `data/noon/`.
- Do not search, retrieve, summarize, or extract evidence from noon documents.
- Do not use future evidence when forming evening hypotheses.
- Do not infer the final solution from future documents.
- Do not execute notebook cells that reveal noon evidence.

Read-only byte-level integrity verification is permitted, provided that it does not decode, display, or analyze document contents.

Apply temporal eligibility filtering before retrieval.

Evidence must be available at the investigation timestamp and must not belong to the excluded document set.

## 6. Implementation Guidelines

Implement only the currently authorized project step.

Follow the existing function signatures, input types, output structures, and validation contracts.

Prefer:

- Simple and readable Python.
- Descriptive variable names.
- Deterministic behavior where required.
- Explicit handling of edge cases.
- Existing project utilities.
- Minimal, targeted changes.

Avoid:

- Unnecessary abstractions.
- Premature optimization.
- Overengineering.
- Unnecessary classes.
- Additional frameworks such as LangChain or LlamaIndex unless explicitly approved.
- Refactoring unrelated code.

Do not hardcode investigation answers, document identifiers, evidence references, or expected evaluation results into generic retrieval and validation functions.

Evidence references may be used in explicit evaluation cases and investigation notes where required by the specification.

## 7. RAG and Evaluation Integrity

Maintain a clear separation between:

- Document eligibility.
- Evidence retrieval.
- Context construction.
- LLM generation.
- Citation validation.
- Evaluation.
- Human interpretation.

Retrieval must operate only on eligible documents.

Context construction must preserve original evidence text and references.

The LLM must not be treated as an authoritative source of facts.

Do not manually correct, rewrite, or fabricate generated model responses.

Preserve actual model outputs, including incorrect answers.

Distinguish retrieval failures, context construction failures, generation failures, and citation failures.

Do not modify evaluation criteria to improve reported results.

Use the same approved model and generation settings across the five required final experiments.

Preview responses are not acceptable as final experiment results.

## 8. Testing and Validation

Before reporting a task as complete:

- Execute the relevant existing validation checks.
- Verify logical correctness, not only syntax.
- Check relevant edge cases.
- Confirm that protected code and source data remain unchanged.
- Review the Git diff.
- Report actual validation results.

Do not claim that tests passed unless they were executed successfully.

Do not execute the entire notebook before the user explicitly authorizes it.

If validation fails, investigate and report the root cause rather than weakening the checks.

## 9. Security and Configuration

Never expose, print, or commit API keys, access tokens, credentials, or secrets.

Keep local configuration in ignored environment files.

Do not commit:

- `.env`
- `.env.local`
- `.venv/`
- Python caches
- Model weights
- Temporary files

Preserve `.env.example` as a safe configuration template.

## 10. Git Workflow

The user controls Git commits and repository publication.

Do not execute:

- `git commit`
- `git push`
- `git reset --hard`
- `git clean`
- Force pushes
- History rewriting

without explicit user authorization.

Use read-only Git commands to inspect repository state and changes.

Do not revert unrelated user changes.

Keep modifications limited to the authorized task.

## 11. Agent Workflow

For every task:

1. Understand the requested scope.
2. Inspect only the relevant and authorized files or notebook cells.
3. Explain the proposed approach briefly.
4. Identify assumptions, risks, and ambiguities.
5. Implement the authorized changes.
6. Execute relevant validation checks.
7. Review the resulting diff.
8. Report the results.
9. Stop and wait for the next instruction.

Do not proceed automatically to the next investigation stage.

Do not solve the entire project in one operation.

## 12. Communication and Learning

Communicate with the user in Russian.

Keep technical terminology in English where appropriate.

Explain:

- What was changed.
- Why it was changed.
- How the implementation works.
- Which checks were executed.
- What limitations or risks remain.

Distinguish facts from assumptions and inferences.

Challenge incorrect assumptions and report technical problems directly.

Prioritize solutions that the user can understand, explain, maintain, and defend independently.

## 13. Definition of Done

The project is complete when:

- All mandatory requirements of the official specification are satisfied.
- All required functions are implemented.
- Relevant provided validation checks pass.
- Source data remains unchanged.
- Temporal data leakage is prevented.
- All five required LLM experiments have actual saved outputs.
- Model configuration is documented.
- Investigation conclusions are supported by evidence.
- Known limitations and failures are documented.
- The final notebook runs successfully from a clean kernel.
- Required outputs are saved.
- The repository contains all required reproducibility files.
- No secrets or prohibited artifacts are committed.

The official project specification remains the final acceptance authority.