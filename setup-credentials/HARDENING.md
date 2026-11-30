<!-- markdownlint-disable -->

# Hardening Report: docker--cagent-action--setup-credentials/v1.5.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **docker--cagent-action--setup-credentials/v1.5.4** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step 'Verify credentials were obtained' writes a value to $GITHUB_ENV that comes from an inherited process env var, and does not sanitize it first: `echo "CAGENT_ACTION_ROOT=$(cd "$GITHUB_ACTION_PATH/.." && pwd)" >> "$GITHUB_ENV"`. The script reads $GITHUB_ACTION_PATH but never sets it. The check's scope rule treats such variables as untrusted, and newlines are not stripped before the write. The runner normally sets GITHUB_ACTION_PATH, so the real risk is low. The check's rules still require the fix: store the result in a variable, pass it through `printf '%s' "$root" | tr -d '\n\r'`, then write the cleaned value.

Locations:

- `action.yml:23`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup-credentials/action.yml b/setup-credentials/action.yml
index 21c7f7a..d806b53 100644
--- a/setup-credentials/action.yml
+++ b/setup-credentials/action.yml
@@ -3,15 +3,30 @@ description: 'Fetch credentials from AWS Secrets Manager via OIDC'
 runs:
   using: composite
   steps:
     - name: Setup Node.js
       uses: actions/setup-node@48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e # v6.4.0
       with:
         node-version: '24'
-
     - name: Fetch credentials
       shell: bash
       run: node "$GITHUB_ACTION_PATH/../dist/credentials.js"
-
     - name: Verify credentials were obtained
       shell: bash
       run: |

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

The 'Verify credentials were obtained' step in action.yml used to write `$(cd "$GITHUB_ACTION_PATH/.." && pwd)` straight into $GITHUB_ENV. It now saves that path in a variable, strips newline and carriage-return characters with `tr -d '\n\r'`, and writes the cleaned value. I added `|| true` to the capture so the step behaves as before: upstream ran the command inside echo, so a failure there never stopped the step. Nothing was tested or run.

The previous patch only removed blank lines between steps and made no security change. The one security-relevant line it shows, actions/setup-node pinned to commit 48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e (v6.4.0), is already in the file, so there was nothing to re-apply.

