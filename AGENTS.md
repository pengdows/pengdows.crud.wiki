# Repository Guidelines

## Project Structure & Module Organization
- Root consists entirely of MediaWiki documentation (`*.mediawiki`) for `pengdows.crud`.
- Key sections: `EntityHelper.mediawiki`, `SqlContainer.mediawiki`, `ExtendingEntityHelper.mediawiki`, and supporting pages under descriptive filenames (e.g., `Primary-Keys-and-Pseudokeys.mediawiki`). Follow the alphabetical grouping for new additions.
- No compiled binaries or nested source directories exist; treat each file as a standalone module.

## Build, Test, and Development Commands
- This repository is documentation-only. No build/test harnesses run automatically.
- Use `git status`, `git add`, and `git commit` to track changes; `git diff` to review diffs before committing.
- For previewing, open the MediaWiki files in a compatible viewer or use Markdown previewers (`pandoc`/`mdbook` optional) if you need rendered output locally.

## Coding Style & Naming Conventions
- Preserve MediaWiki markup, keep headings consistent (`=` for top-level, `==` for subsections) and wrap C# snippets in `<pre><code class="language-csharp">…</code></pre>` blocks when previewing on GitHub.
- Follow existing naming conventions: descriptive filenames with title-case words separated by hyphens (e.g., `Dependency-Injection-Setup.mediawiki`).
- Keep sentences short, use present-tense bullet lists, and prefer active voice when describing behavior or instructions.

## Testing Guidelines
- There is no automated test suite; rely on manual verification. Read through the rendered page (GitHub preview or MediaWiki view) to ensure formatting is intact after edits.
- For conceptual correctness, cross-reference related pages listed in each doc’s “Related Pages” section.

## Commit & Pull Request Guidelines
- Use conventional commits centered on documentation (`docs: update EntityHelper explanation`). Cite the affected page in the commit summary.
- PR descriptions should summarize the purpose, note any manual verification performed (e.g., “Previewed MediaWiki render locally”), and mention related issues or docs if applicable.
- Provide links to any referenced external sources and include screenshots only when visual layout changes require them.

## Security & Configuration Notes
- This repo contains no secrets or runtime configuration; change files only under version control.
- Do not add binary assets; keep all content text-based to maintain repository readability.
