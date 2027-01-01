# Project pipeline template

Adding the label `stage:refine` to an issue makes Claude post one comment with
requirements. Design, build and test stages are not built yet.

For a new project made with "Use this template":

1. Settings > Rules > Rulesets > New ruleset > Import a ruleset: `setup/ruleset-main.json`.
2. Settings > Secrets and variables > Actions: add `CLAUDE_CODE_OAUTH_TOKEN`.
3. Actions > setup-check > Run workflow. Everything must say OK.
4. Fill in `CLAUDE.md`, `docs/principles/nfr.md` and `pipeline.yml` through a pull request.
5. New issue > Wish, then add the label `stage:refine`.
