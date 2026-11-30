<!-- markdownlint-disable -->

# Hardening Report: docker--cagent-action--review-pr/v1.5.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **docker--cagent-action--review-pr/v1.5.4** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Resolve PR number and comment ID' step puts GitHub expressions straight into the run: script: PR_NUMBER="${{ github.event.pull_request.number }}" (line 95), PR_NUMBER="${{ github.event.issue.number }}" (line 98) and COMMENT_ID="${{ github.event.comment.id }}" (line 110). Move these into env: variables and reference them as quoted shell variables.

Locations:

- `action.yml:95`
- `action.yml:98`
- `action.yml:110`

### script-injection (severity: high)

Rule (a): the 'Evaluate review lock' step puts a step output expression straight into the run: script: if [ -n "${{ steps.review-lock.outputs.cache-matched-key }}" ]; then. The cache key contains repository and PR-number data. Pass it through env: instead.

Locations:

- `action.yml:161`

### github-env-injection (severity: high)

The 'Resolve PR number and comment ID' step writes values from inputs.pr-number and inputs.comment-id (through PR_NUMBER_INPUT and COMMENT_ID_INPUT) to $GITHUB_OUTPUT with no printf '%s' | tr -d '\n\r' step first: echo "pr-number=$PR_NUMBER" >> $GITHUB_OUTPUT and echo "comment-id=$COMMENT_ID" >> $GITHUB_OUTPUT. A newline in either value can add extra outputs.

Locations:

- `action.yml:104`
- `action.yml:112`

### github-env-injection (severity: high)

The 'Resolve GitHub token' step writes inputs.github-token (through EXPLICIT_TOKEN) and github.token to $GITHUB_OUTPUT with no newline-stripping step: echo "token=$EXPLICIT_TOKEN" >> $GITHUB_OUTPUT.

Locations:

- `action.yml:130`

### github-env-injection (severity: high)

The 'Collect pending feedback' step uses a fixed heredoc delimiter: echo "prompt<<FEEDBACK_EOF"; echo "$COMBINED"; echo "FEEDBACK_EOF" >> $GITHUB_OUTPUT. $COMBINED is built from feedback artifact bodies, which developers write. A line equal to FEEDBACK_EOF ends the block early, and every line after it becomes a new output. Generate the delimiter from /dev/urandom on every run.

Locations:

- `action.yml:630`

### github-env-injection (severity: high)

The 'Build review context' step uses a fixed heredoc delimiter: echo "review_prompt<<PROMPT_EOF"; cat review_context.md; echo "PROMPT_EOF" >> $GITHUB_OUTPUT. The content includes inputs.additional-prompt (EXTRA_PROMPT) and the PR title and body, all of which an attacker can control. A line equal to PROMPT_EOF lets them add arbitrary outputs. Use a random delimiter.

Locations:

- `action.yml:736`

### github-env-injection (severity: high)

The 'Post clean summary' step writes REVIEW_URL to $GITHUB_OUTPUT with no newline-stripping step: echo "review-url=$REVIEW_URL" >> $GITHUB_OUTPUT. REVIEW_URL is built from the REPOSITORY env var and PR_NUMBER, and PR_NUMBER comes from steps.resolve-context.outputs.pr-number, which traces back to inputs.pr-number.

Locations:

- `action.yml:821`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/review-pr/action.yml b/review-pr/action.yml
index 206ac8e..62a6c2f 100644
--- a/review-pr/action.yml
+++ b/review-pr/action.yml
@@ -1,7 +1,6 @@
 name: "PR Review with docker-agent"
 description: "AI-powered pull request review with automatic learning from feedback"
 author: "Docker"
-
 inputs:
   pr-number:
     description: "Pull request number to review (auto-detected from github.event if not provided)"
@@ -67,7 +66,6 @@ inputs:
     description: "Auto-filter cap: if the diff exceeds this many lines after removing score-0 files, lowest-risk files are progressively excluded until it fits. Set to 0 to disable. Default: 3000."
     required: false
     default: "3000"
-
 outputs:
   exit-code:
     description: "Exit code from the review"
@@ -75,10 +73,26 @@ outputs:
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
@@ -88,34 +102,38 @@ runs:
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
+        echo "pr-number=$safe_pr" >> $GITHUB_OUTPUT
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
+        echo "comment-id=$safe_comment" >> $GITHUB_OUTPUT
+        if [ -n "$safe_comment" ]; then
+          echo "✅ Resolved comment ID: $safe_comment"
         else
           echo "ℹ️  No comment ID - reactions will be skipped"
         fi
-
     # ========================================
     # GitHub Token Resolution
     # ========================================
@@ -127,15 +145,16 @@ runs:
       run: |
         if [ -n "$EXPLICIT_TOKEN" ]; then
           echo "✅ Using provided github-token"
-          echo "token=$EXPLICIT_TOKEN" >> $GITHUB_OUTPUT
+          safe_token=$(printf '%s' "$EXPLICIT_TOKEN" | tr -d '\n\r')
+          echo "token=$safe_token" >> $GITHUB_OUTPUT
         else
           echo "ℹ️  Using default github.token"
-          echo "token=$DEFAULT_TOKEN" >> $GITHUB_OUTPUT
+          safe_token=$(printf '%s' "$DEFAULT_TOKEN" | tr -d '\n\r')
+          echo "token=$safe_token" >> $GITHUB_OUTPUT
         fi
       env:
         EXPLICIT_TOKEN: ${{ inputs.github-token }}
         DEFAULT_TOKEN: ${{ github.token }}
-
     # Concurrent review guard: best-effort lock using GitHub Actions cache.
     # There is a narrow race window where two runs starting within seconds
     # can both pass the check before either saves its lock. This is accepted
@@ -143,7 +162,7 @@ runs:
     # the window is small enough tha
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

action.yml: moved github.event.pull_request.number, issue.number and comment.id into env vars (EVENT_PR_NUMBER, EVENT_ISSUE_NUMBER, EVENT_COMMENT_ID) in the resolve-context step. Moved steps.review-lock.outputs.cache-matched-key into the CACHE_MATCHED_KEY env var. Newlines are now stripped (printf '%s' | tr -d '\n\r') before pr-number, comment-id, token and review-url are written to GITHUB_OUTPUT. The fixed FEEDBACK_EOF and PROMPT_EOF heredoc delimiters are now random, drawn from /dev/urandom on each run. Multi-line values are written unchanged. This repeats the changes from the previous harden (prior-fix).

