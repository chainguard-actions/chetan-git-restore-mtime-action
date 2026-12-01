<!-- markdownlint-disable -->

# Hardening Report: chetan--git-restore-mtime-action/v2.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **chetan--git-restore-mtime-action/v2.1.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violated: the expression ${{ inputs.working-directory }} is placed directly inside the run: script: `cd "${{ inputs.working-directory }}" && "$GITHUB_ACTION_PATH"/git-restore-mtime`. The value is substituted into the script before bash parses it, so a value containing a double quote followed by shell metacharacters can run commands. Fix: pass the input through env (for example `WORKING_DIRECTORY: ${{ inputs.working-directory }}`) and use `cd "$WORKING_DIRECTORY"`.

Locations:

- `action.yml:17`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.working-directory }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:17`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 3028d3e..3a256a8 100644
--- a/action.yml
+++ b/action.yml
@@ -12,6 +12,25 @@ branding:
 runs:
   using: "composite"
   steps:
     - shell: bash
+      env:
+        WORKING_DIRECTORY: ${{ inputs.working-directory }}
       run: |
-        cd "${{ inputs.working-directory }}" && "$GITHUB_ACTION_PATH"/git-restore-mtime
+        cd "$WORKING_DIRECTORY" && "$GITHUB_ACTION_PATH"/git-restore-mtime

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved inputs.working-directory into the step's env as WORKING_DIRECTORY and referenced it as "$WORKING_DIRECTORY" in the bash run script, re-applying the previous harden's patch.

