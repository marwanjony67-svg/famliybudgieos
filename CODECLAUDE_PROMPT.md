# CodeClaude task: develop the BudgieOS Family repository

You are working in https://github.com/marwanjony67-svg/famliybudgieos.

## Mission
Turn this repository into a maintainable catalog and shared development platform for 300 BudgieOS-family operating-system concepts. The catalog is a roadmap, not a claim that 300 operating systems already exist.

## Rules
- Inspect the current repository before editing. Preserve existing work.
- Use original code. Do not copy proprietary operating-system source code or branding assets.
- Treat BNU/BUDOS as the project's planned kernel foundation, not an already finished kernel.
- Prefer a shared core with edition profiles over 300 duplicated kernels.
- Use C, C++20, and Assembly for low-level components; use C# and PowerShell for developer tools where useful.
- Clearly label unsupported hardware, unfinished features, and experimental code.
- Do not claim that an ISO boots or hardware works unless you actually build and test it.
- Never run destructive commands or overwrite user data without approval.

## First milestones
1. Validate the 300-entry catalog and ensure names are unique.
2. Add docs/architecture.md describing kernel, bootloader, BudgieFS, drivers, desktop, and variant profiles.
3. Add docs/contribution.md and a status schema for every OS concept.
4. Add a minimal QEMU development target and reproducible build/test scripts for the chosen host environment.
5. Add CI that checks formatting, catalog uniqueness, and builds only components that are genuinely implemented.
6. Propose the next small implementation milestone before making broad architectural changes.

## Required report
Summarize files changed, commands run, tests passed/failed, known limitations, and the exact next step. Do not claim completion if tests were not run.
