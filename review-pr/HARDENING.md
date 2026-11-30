<!-- markdownlint-disable -->

# Hardening Report: docker--cagent-action--review-pr/v1.5.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **docker--cagent-action--review-pr/v1.5.5** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Resolve PR number and comment ID' step puts GitHub expressions straight into the run: script: `PR_NUMBER="${{ github.event.pull_request.number }}"`, `PR_NUMBER="${{ github.event.issue.number }}"` and `COMMENT_ID="${{ github.event.comment.id }}"`. Move these values into env: variables and reference them as quoted shell variables.

Locations:

- `action.yml:98`
- `action.yml:101`
- `action.yml:113`

### script-injection (severity: high)

Rule (a): the 'Evaluate review lock' step puts a step output straight into the run: script: `if [ -n "${{ steps.review-lock.outputs.cache-matched-key }}" ]; then`. The cache key includes the PR number, which comes from the workflow. Pass the value through an env: variable instead.

Locations:

- `action.yml:164`

### github-env-injection (severity: high)

The 'Resolve PR number and comment ID' step writes values from inputs.pr-number / inputs.comment-id (or github.event) to $GITHUB_OUTPUT without stripping newlines: `echo "pr-number=$PR_NUMBER" >> $GITHUB_OUTPUT` and `echo "comment-id=$COMMENT_ID" >> $GITHUB_OUTPUT`. Run each value through `printf '%s' ... | tr -d '\n\r'` before the write.

Locations:

- `action.yml:107`
- `action.yml:115`

### github-env-injection (severity: high)

The 'Resolve GitHub token' step writes EXPLICIT_TOKEN (from inputs.github-token) and DEFAULT_TOKEN to $GITHUB_OUTPUT without stripping newlines: `echo "token=$EXPLICIT_TOKEN" >> $GITHUB_OUTPUT`.

Locations:

- `action.yml:133`

### github-env-injection (severity: high)

Rule (f): the 'Collect pending feedback' step writes $COMBINED to $GITHUB_OUTPUT between a fixed heredoc delimiter (`echo "prompt<<FEEDBACK_EOF"` ... `echo "FEEDBACK_EOF"`). $COMBINED is built from feedback artifacts that contain comment bodies anyone can write. A body with a line equal to FEEDBACK_EOF ends the block early and can add extra outputs. Generate the delimiter from /dev/urandom on every run.

Locations:

- `action.yml:633`

### github-env-injection (severity: high)

Rule (f): the 'Build review context' step writes review_context.md to $GITHUB_OUTPUT between a fixed heredoc delimiter (`echo "review_prompt<<PROMPT_EOF"` ... `echo "PROMPT_EOF"`). The file holds the PR title, body and branch names, which the PR author controls, plus inputs.additional-prompt. A line equal to PROMPT_EOF ends the block early and adds extra outputs. Use a random delimiter generated on every run.

Locations:

- `action.yml:739`

### github-env-injection (severity: high)

The 'Post clean summary' step writes REVIEW_URL to $GITHUB_OUTPUT without stripping newlines: `echo "review-url=$REVIEW_URL" >> $GITHUB_OUTPUT`. REVIEW_URL is built from PR_NUMBER (steps.resolve-context.outputs.pr-number, which comes from inputs) and REPOSITORY.

Locations:

- `action.yml:825`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/review-pr/action.yml b/review-pr/action.yml
index a6f91e7..60f8f67 100644
--- a/review-pr/action.yml
+++ b/review-pr/action.yml
@@ -4,7 +4,6 @@
 name: "PR Review with docker-agent"
 description: "AI-powered pull request review with automatic learning from feedback"
 author: "Docker"
-
 inputs:
   pr-number:
     description: "Pull request number to review (auto-detected from github.event if not provided)"
@@ -70,7 +69,6 @@ inputs:
     description: "Auto-filter cap: if the diff exceeds this many lines after removing score-0 files, lowest-risk files are progressively excluded until it fits. Set to 0 to disable. Default: 3000."
     required: false
     default: "3000"
-
 outputs:
   exit-code:
     description: "Exit code from the review"
@@ -78,10 +76,26 @@ outputs:
   review-url:
     description: "URL to the posted review"
     value: ${{ steps.post-summary.outputs.review-url }}
-
 runs:
   using: "composite"
   steps:
     # ========================================
     # SETUP
     # ========================================
@@ -91,34 +105,38 @@ runs:
       env:
         PR_NUMBER_INPUT: ${{ inputs.pr-number }}
         COMMENT_ID_INPUT: ${{ inputs.comment-id }}
+        EVENT_PR_NUMBER: ${{ github.event.pull_request.number }}
+        EVENT_ISSUE_NUMBER: ${{ github.event.issue.number }}
+        EVENT_COMMENT_ID: ${{ github.event.comment.id }}
       run: |
         # Resolve PR number: input > pull_request event > issue event
         PR_NUMBER="$PR_NUMBER_INPUT"
         if [ -z "$PR_NUMBER" ]; then
-          PR_NUMBER="${{ github.event.pull_request.number }}"
+          PR_NUMBER="$EVENT_PR_NUMBER"
         fi
         if [ -z "$PR_NUMBER" ]; then
-          PR_NUMBER="${{ github.event.issue.number }}"
+          PR_NUMBER="$EVENT_ISSUE_NUMBER"
         fi
         if [ -z "$PR_NUMBER" ]; then
           echo "❌ Could not determine PR number. Provide pr-number input or trigger from a PR event."
           exit 1
         fi
-        echo "pr-number=$PR_NUMBER" >> $GITHUB_OUTPUT
-        echo "✅ Resolved PR number: $PR_NUMBER"
+        safe_pr=$(printf '%s' "$PR_NUMBER" | tr -d '\n\r')
+        echo "pr-number=$safe_pr" >> "$GITHUB_OUTPUT"
+        echo "✅ Resolved PR number: $safe_pr"
 
         # Resolve comment ID: input > comment event (optional, for reactions)
         COMMENT_ID="$COMMENT_ID_INPUT"
         if [ -z "$COMMENT_ID" ]; then
-          COMMENT_ID="${{ github.event.comment.id }}"
+          COMMENT_ID="$EVENT_COMMENT_ID"
         fi
-        echo "comment-id=$COMMENT_ID" >> $GITHUB_OUTPUT
-        if [ -n "$COMMENT_ID" ]; then
-          echo "✅ Resolved comment ID: $COMMENT_ID"
+        safe_comment=$(printf '%s' "$COMMENT_ID" | tr -d '\n\r')
+        echo "comment-id=$safe_comment" >> "$GITHUB_OUTPUT"
+        if [ -n "$safe_comment" ]; then
+          echo "✅ Resolved comment ID: $safe_comment"
         else
           echo "ℹ️  No comment ID - reactions will be skipped"
         fi
-
     # ========================================
     # GitHub Token Resolution
     # ========================================
@@ -130,15 +148,16 @@ runs:
       run: |
         if [ -n "$EXPLICIT_TOKEN" ]; then
           echo "✅ Using provided github-token"
-          echo "token=$EXPLICIT_TOKEN" >> $GITHUB_OUTPUT
+          safe_token=$(printf '%s' "$EXPLICIT_TOKEN" | tr -d '\n\r')
+          echo "token=$safe_token" >> "$GITHUB_OUTPUT"
         else
           echo "ℹ️  Using default github.token"
-          echo "token=$DEFAULT_TOKEN" >> $GITHUB_OUTPUT
+          safe_token=$(printf '%s' "$DEFAULT_TOKEN" | tr -d '\n\r')
+          echo "token=$safe_token" >> "$GITHUB_OUTPUT"
         fi
       env:
         EXPLICIT_TOKEN: ${{ inputs.github-token }}
         DEFAULT_TOKEN: ${{ github.token }}
-
     # Concurrent review guard: best-effort lock using GitHub Actions cache.
     # There is a narrow race window where two runs starting within seconds
     # can both pass the check before either saves its lock. This is accepted
@@ -146,7 +165,7 @@ runs:
     # the window is small en
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

action.yml changes:
- Resolve PR number and comment ID: moved github.event.pull_request.number, github.event.issue.number and github.event.comment.id into env vars (EVENT_PR_NUMBER, EVENT_ISSUE_NUMBER, EVENT_COMMENT_ID). Newlines are now stripped from the pr-number and comment-id values before they are written to $GITHUB_OUTPUT.
- Resolve GitHub token: newlines are stripped from the token before it is written to $GITHUB_OUTPUT.
- Evaluate review lock: moved steps.review-lock.outputs.cache-matched-key into the CACHE_MATCHED_KEY env var.
- Collect pending feedback and Build review context: the fixed FEEDBACK_EOF and PROMPT_EOF delimiters are replaced with random ones drawn from /dev/urandom on each run. The multi-line values themselves are unchanged.
- Post clean summary: newlines are stripped from review-url before it is written.
These edits redo the visible part of the previous patch. That patch was cut off and showed lines it added near the start of runs.steps whose content I couldn't see, so I couldn't recreate them. I found no remaining ${{ }} expressions inside run: scripts.

