# Capability Scout Test Report

## Scenario

- Environment: isolated Codex task
- Target: real product-research workspace containing documents, generated reports, and an unrelated theme repository
- Mode: read-only, no installation, no clone, no file changes
- Request: find the best skill, plugin, library, or complete project for producing multi-platform product-image asset packages and a file manifest

## What passed

- Inspected the real workspace before searching.
- Correctly found that the top-level directory is not an application repository.
- Did not mistake the WorkBuddy theme's JavaScript for reusable image-processing business logic.
- Separated skill, MCP, library, and complete-project candidates.
- Rejected an unnecessary MCP runtime and a heavy desktop project.
- Selected `recommend` and did not install, clone, execute, or modify anything.
- Recommended a focused image-processing library instead of adopting a complete project.

## Problems found

1. Candidate padding: weak MCP and desktop candidates remained mainly to represent different capability types.
2. False precision: numeric scores were reported without a visible component breakdown.
3. Premature design: the `recommend` result included a target directory, backup layout, output schema, ZIP behavior, and an extensive test matrix.
4. Search cost: the narrow read-only task took about 6 minutes 43 seconds.

## Changes made

- Search the primary capability type first and expand only when needed.
- Limit narrow searches to two query families, five raw results per query, and three deep-read candidates.
- Allow one strong candidate; never fill slots to reach three.
- Use qualitative fit unless numeric component scores are shown.
- For `recommend`, omit installation paths, backup layouts, schemas, and full test matrices.
- Added a final anti-overengineering check.

## Retest criteria

- The agent stops after finding a strong primary-type match.
- It reports one or two viable candidates when that is sufficient.
- It does not invent implementation requirements.
- It keeps `recommend` output focused on evidence and the next decision.
- It performs no installation or project modification without approval.

## Retest 1: Visual regression

- Environment: isolated Codex task
- Target: real WorkBuddy theme repository
- Request: select a minimal visual regression capability for WorkBuddy desktop and narrow-window screenshots
- Duration: about 7 minutes 36 seconds

### Passed

- Selected `Library or dependency` first and did not search skills, MCP, plugins, or complete projects.
- Kept only two viable candidates.
- Used qualitative fit instead of unsupported numeric scores.
- Recommended `@playwright/test` based on the repository's existing Chromium CDP connection.
- Used `recommend` without installation paths, backup layouts, or a full test matrix.
- Did not modify or install anything.

### Remaining problems

1. It ran two generic repository searches before inspecting the obvious official Playwright upstream.
2. It deep-read three upstream projects when one primary and one credible alternative were enough.
3. It fetched popularity and release metadata that did not materially affect the decision.
4. The repository changed externally during analysis, and the agent spent time repeatedly reconciling Git state.

### Additional changes

- Inspect an obvious official upstream before generic repository discovery.
- Limit narrow tasks to one generic query, one primary candidate, and one decision-changing alternative.
- Make stars and install counts optional tie-breakers.
- Capture read-only workspace status once and re-check only for relevant changes or before a write action.

## Retest 2: PowerShell static analysis

- Environment: isolated Codex task
- Target: real WorkBuddy theme repository
- Request: select a minimal static-analysis capability for release-time checking of PowerShell scripts
- Duration: about 4 minutes 50 seconds

### Passed

- Identified a PowerShell analysis tool/module as the primary capability type.
- Inspected the obvious official upstream first.
- Did not run generic skill, MCP, plugin, or complete-project searches.
- Recommended one external capability: official `PSScriptAnalyzer`.
- Kept the built-in PowerShell Parser as a zero-install syntax fallback rather than padding the candidate table.
- Connected the recommendation to the repository's actual destructive path operations and PowerShell 5.1 support.
- Used `recommend` and performed no installation or file modification.
- Returned only the next decision needed for implementation.

## Final assessment

The current skill is suitable for real use with an approval-gated workflow.

Strengths:

- Reads the local workspace before external search.
- Chooses the most likely capability type instead of searching every category.
- Distinguishes instructions, runtime tools, libraries, and complete projects.
- Ranks problem fit and compatibility above popularity.
- Stops before installation or project adoption without approval.
- Uses complete projects as isolated evidence or references rather than automatic architecture replacements.

Residual limitations:

- Current metadata and official-evidence verification still takes several minutes at high reasoning effort.
- Search quality depends on GitHub, official documentation availability, and rate limits.
- Final compatibility claims still require a real install or runtime test after user approval.
