# onboard-existing-docs Skill — Experience Report

**Date:** 2026-08-13
**Downstream repo:** `testing-onboarding-discourse-k8s`
**Template repo:** `platform-engineering-documentation-files` (commit `f4c86fd`)

---

## What went smoothly

- **Triage script (Phase 1):** The triage script ran without issues and produced a clear, structured JSON report. The status categories (`identical`, `minor_diff`, `missing`, `templated_needs_manual`) were intuitive and made it easy to assess the onboarding effort upfront.
- **Variable mapping (Phase 2):** The mapping table in `resolve-conf-py.md` was comprehensive and well-organized. All 22 variables had clear descriptions of where to find them in the downstream `conf.py`, making extraction straightforward.
- **Diff review (Phase 3):** The two `minor_diff` files had trivial differences (trailing newline, syntax typo), making the review quick. The three-option decision model (accept template / keep downstream / manual merge) was clear and covered all cases.
- **Build verification:** The docs build passed on the first attempt after onboarding, confirming the variable mappings and file copies were correct.
- **Overall structure:** The three-phase decomposition (triage → conf.py → diffs + verify) was logical and each phase built cleanly on the previous one.

## What was confusing or challenging

- **`cruft link` with remote URL vs. local path:** The skill instructs linking against the GitHub URL (`https://github.com/canonical/platform-engineering-documentation-files`). However, the template's cookiecutter structure only existed on the `feat/cruft` branch, not on the remote's default branch (`main`). When `cruft update` ran, it cloned the remote repo and could not find the `cookiecutter.json` at the linked commit, failing with `UnableToFindCookiecutterTemplate`. The workaround was to re-link using the local filesystem path and then manually update `.cruft.json` to use the GitHub URL afterward. This was the most time-consuming issue in the entire process.
- **`cruft update` requires a clean git tree:** The skill's Phase 1 creates `.cruft.json` and Phase 2 immediately runs `cruft update`, but `cruft update` refuses to run on an unclean working tree. The skill doesn't mention that `.cruft.json` must be committed between `cruft link` and `cruft update`. This caused an extra round-trip.
- **`cruft update` returning "nothing to do":** After linking at the same commit the template HEAD is on, `cruft update` correctly reports nothing to do. The skill's Phase 2 Step 5 implies `cruft update` will render `docs/conf.py` with the template variables and present diffs, but this only happens when there's actually a commit gap between the linked commit and the template HEAD. The skill could clarify this expected behavior.
- **Local path leaking into `.cruft.json`:** When using a local path for `cruft link`, both the `template` and `_template` fields in `.cruft.json` record the absolute local path. This had to be manually fixed to the GitHub URL before committing, which the skill doesn't cover.

## Recommendations

1. **Add a note about committing `.cruft.json` before running `cruft update`.** Between Phase 1 Step 6 (cruft link) and Phase 2 Step 5 (cruft update), explicitly instruct the agent to `git add .cruft.json && git commit` so the working tree is clean.

2. **Document the branch/commit availability prerequisite.** The skill assumes the template commit used for linking is reachable from the remote's default branch. Add a note that if the cookiecutter structure lives on a non-default branch, either (a) the branch must be merged to the default branch first, or (b) `cruft link` should use a local path with a post-link fixup of the `template` and `_template` fields in `.cruft.json`.

3. **Clarify expected `cruft update` behavior when linking at HEAD.** In Phase 2 Step 5, note that if the linked commit equals the template HEAD, `cruft update` will report "nothing to do" — this is expected and not an error. The conf.py rendering and missing-file creation only happen when there's a commit gap.

4. **Add a post-link fixup step for `.cruft.json` URL.** If a local path was used for `cruft link`, add an explicit step to replace the local path with the canonical GitHub URL in both the `template` and `_template` fields before committing.

5. **Consider adding `--no-input` support for `cruft link`.** The 22-variable interactive prompt is tedious for an automated agent. If cruft supports passing variables via `--extra-context` or a JSON file, documenting that approach would streamline Phase 1 significantly.
