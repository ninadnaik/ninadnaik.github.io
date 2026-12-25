# TODOS

Future work only. Delete items once done; current reality lives in README.md.

## Immediate

### Remove duplicate titles from older posts
- **What:** Delete the `#` heading at the top of the body in five posts:
  `01_intelligence`, `02_tree-search`, `04_abstractions`, `dd_llms-io-layer` and
  `macro_trust-regimes`.
- **Why:** The theme already shows the frontmatter `title`, so these posts show their
  title twice. On "Where Do Abstractions Come From?" the second one is a leftover
  heading that reads **"Essay 4"**.
- **Outcome:** Each post shows its title once, matching the convention in README.
- **Effort:** Under a minute, plus about a minute to deploy.

### Stop tracking `.DS_Store` files
- **What:** Remove the tracked `.DS_Store` files from git and add `.DS_Store` to
  `.gitignore`.
- **Why:** These macOS system files keep showing up as uncommitted changes.
- **Outcome:** A clean `git status` after browsing folders in Finder.
- **Effort:** Under a minute.

## Decisions needed

### Revive or delete the research triage automation
- **What:** `.github/workflows/triage_inbox.yml` is disabled for inactivity and its
  script (`scripts/triage_inbox.py`) is missing. Either restore the script, set the
  `GH_PAT` and `OPENAI_API_KEY` secrets and re-enable it, or delete the workflow.
- **Why:** As it stands it's dead configuration that suggests a working pipeline.
- **Outcome:** Either a working weekly triage, or no workflow file.
- **Effort:** Deleting takes under a minute; reviving depends on whether the script
  can be recovered (it isn't in this repo).
