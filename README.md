# Salesforce JavaScript Alert Blocker

A GitHub Actions workflow template for Salesforce repositories. It scans tracked JavaScript, TypeScript, and HTML files for direct executable `alert(...)` and `window.alert(...)` calls.

When a match is found, the workflow:
- Fails the GitHub Actions check.
- Prints the file path, line number, matching line, branch, commit, and run details.
- Emits a GitHub Actions error annotation for the matching file and line.
- Reads repository files without editing Salesforce source files.

## Quick start

1. Copy `.github/workflows/block-js-alert.yml` into the same path in your Salesforce repository.
2. Commit and push the workflow file.
3. Open the repository's **Actions** tab and confirm the workflow runs.
4. Add a test call (see **Test it**) and verify the run fails.

The workflow listens to pushes on branches and pull requests targeting branches.

## Require the check before merge

A failed workflow does not automatically prevent merging. To enforce it:

1. Open repository **Settings**.
2. Configure a branch protection rule or repository ruleset for the branch you want to protect (for example, `main`).
3. Enable **Require a pull request before merging**, if appropriate.
4. Enable **Require status checks to pass before merging**.
5. Select **Detect JavaScript alert() usage** as a required check.
6. Save the rule and verify it with a test pull request.

GitHub's interface can vary by plan and repository settings. Confirm the rule applies to the intended target branch.

## Test it

Create a temporary file in the repository root:

```bash
echo "alert('TEST ALERT');" > alert-check-test.js
git add alert-check-test.js
git commit -m "Test JavaScript alert blocker"
git push
```

Open **Actions** and inspect the run. Expected result: the workflow fails and reports `alert-check-test.js`, line `1`.

For the merge-blocking test, create a feature branch and open a pull request into the protected branch. The required check should fail.

Remove the temporary test file after testing:

```bash
git rm alert-check-test.js
git commit -m "Remove temporary alert blocker test"
git push
```

## What is scanned

Tracked files with these extensions:
- `.js`, `.jsx`
- `.ts`, `.tsx`
- `.html`, `.htm`

The scan targets direct calls matching `alert(...)` and `window.alert(...)`, case-insensitively. It attempts to ignore comments and quoted strings. It is a lightweight pattern-based scan, not a complete JavaScript parser; indirect aliases and complex syntax may not be detected.

## Permissions and safety

The workflow declares read-only repository permissions (`contents: read`, `pull-requests: read`) and disables checkout credential persistence. It does not run deployment commands or modify Salesforce source files.

## License

MIT. See [LICENSE](LICENSE).
