<!-- markdownlint-disable -->

# Hardening Report: docker--cagent-action--setup-credentials/v1.5.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **docker--cagent-action--setup-credentials/v1.5.5** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup-credentials/action.yml b/setup-credentials/action.yml
index b473956..9819166 100644
--- a/setup-credentials/action.yml
+++ b/setup-credentials/action.yml
@@ -6,15 +6,30 @@ description: 'Fetch credentials from AWS Secrets Manager via OIDC'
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

**Notes:**

I made no changes because action.yml already contains what the previous harden was protecting. The earlier patch only deleted two blank lines, and the only security-relevant line in it, the pinned actions/setup-node reference, is already in the file: actions/setup-node@48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e # v6.4.0. I looked up the v6.4.0 tag and it resolves to that same commit. The 'run:' steps contain no ${{ }} expressions, so there is nothing to inject. The value written to GITHUB_ENV is a directory path worked out from GITHUB_ACTION_PATH, not something a caller can set.

