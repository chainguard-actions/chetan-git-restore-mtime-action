<!-- markdownlint-disable -->

# Hardening Report: chetan--git-restore-mtime-action/v2.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **chetan--git-restore-mtime-action/v2.3** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: the composite step's run: block puts GitHub expressions straight into the shell script: `cd "${{ inputs.working-directory }}" && "$GITHUB_ACTION_PATH"/git-restore-mtime ${{ inputs.args }}`. Both inputs.working-directory and inputs.args are substituted before the shell parses the script. The double quotes around working-directory do not help, because a value containing a quote can break out of them. inputs.args is unquoted, so shell metacharacters in it (;, |, $(...), backticks) run as commands. Fix: move both values into env: variables (e.g. WORKING_DIRECTORY, ARGS) and reference them as "$WORKING_DIRECTORY". For ARGS, which is a whitespace-separated list, use an array assignment such as `# shellcheck disable=SC2206` followed by `args=($ARGS)` and "${args[@]}".

Locations:

- `action.yml:21`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.working-directory }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:21`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.args }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:21`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 53e4696..b031b4d 100644
--- a/action.yml
+++ b/action.yml
@@ -16,6 +16,32 @@ branding:
 runs:
   using: "composite"
   steps:
     - shell: bash
+      env:
+        WORKING_DIRECTORY: ${{ inputs.working-directory }}
+        INPUT_ARGS: ${{ inputs.args }}
       run: |
-        cd "${{ inputs.working-directory }}" && "$GITHUB_ACTION_PATH"/git-restore-mtime ${{ inputs.args }}
+        args=()
+        if [ -n "$INPUT_ARGS" ]; then
+          printf '%s' "$INPUT_ARGS" | xargs -r true >/dev/null
+          while IFS= read -r -d '' t; do args+=("$t"); done \
+            < <(printf '%s' "$INPUT_ARGS" | xargs -r sh -c 'printf "%s\0" "$@"' sh)
+        fi
+        cd "$WORKING_DIRECTORY" && "$GITHUB_ACTION_PATH"/git-restore-mtime "${args[@]}"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved inputs.working-directory and inputs.args into the step's env (WORKING_DIRECTORY, INPUT_ARGS). Upstream pasted inputs.args straight into the script, so the shell honored quotes in it. To keep that, args is now split with the quote-aware xargs method into a bash array: there's an empty-value guard, an unmatched-quote check, and the shell's built-in printf is run through sh -c. This re-applies the previous harden's patch.

