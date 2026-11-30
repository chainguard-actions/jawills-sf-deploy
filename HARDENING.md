<!-- markdownlint-disable -->

# Hardening Report: jawills--sf-deploy/v1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **jawills--sf-deploy/v1.0** was hardened automatically. 9 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Login to Environment' step puts an expression straight into the run: script: `sf org login sfdx-url --set-default --sfdx-url-file <(echo "${{ inputs.SFDX_AUTH_URL }}")`. The value is pasted into the shell before it runs, so a crafted value containing `"` or `$(...)` can run commands. This also exposes the secret auth URL in the generated script. Fix: pass it through env (SFDX_AUTH_URL: ${{ inputs.SFDX_AUTH_URL }}) and use `<(printf '%s' "$SFDX_AUTH_URL")`.

Locations:

- `action.yml:44`

### script-injection (severity: high)

Rule (a): the 'Generate package.xml' step puts an expression straight into the run: script, unquoted: `sf project generate manifest --source-dir ${{ inputs.SOURCE_DIRECTORY }} --output-dir manifest`. Fix: set the input as an env var and reference it as "$SOURCE_DIRECTORY".

Locations:

- `action.yml:48`

### script-injection (severity: high)

Rule (a): the 'Deploy to Environment' step puts several expressions straight into the run: script: `--wait ${{ inputs.WAIT }}`, `--test-level ${{ inputs.TEST_LEVEL }}` and `if [ "${{ inputs.DRY_RUN }}" = "true" ]`. Fix: move the inputs into env vars and reference them double-quoted ("$WAIT", "$TEST_LEVEL", "$DRY_RUN").

Locations:

- `action.yml:54`
- `action.yml:55`
- `action.yml:58`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.SFDX_AUTH_URL }}" appears directly in run: block of step "Login to Environment"; move to env: map

Locations:

- `action.yml:44`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.SOURCE_DIRECTORY }}" appears directly in run: block of step "Generate package.xml"; move to env: map

Locations:

- `action.yml:48`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.WAIT }}" appears directly in run: block of step "Deploy to Environment"; move to env: map

Locations:

- `action.yml:54`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.TEST_LEVEL }}" appears directly in run: block of step "Deploy to Environment"; move to env: map

Locations:

- `action.yml:55`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.DRY_RUN }}" appears directly in run: block of step "Deploy to Environment"; move to env: map

Locations:

- `action.yml:58`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 27eea56..5667992 100644
--- a/action.yml
+++ b/action.yml
@@ -40,22 +40,30 @@ runs:
         sf --version
     - name: Login to Environment
       shell: bash
+      env:
+        SFDX_AUTH_URL: ${{ inputs.SFDX_AUTH_URL }}
       run: |
-        sf org login sfdx-url --set-default --sfdx-url-file <(echo "${{ inputs.SFDX_AUTH_URL }}")
+        sf org login sfdx-url --set-default --sfdx-url-file <(echo "$SFDX_AUTH_URL")
     - name: Generate package.xml
       shell: bash
+      env:
+        SOURCE_DIRECTORY: ${{ inputs.SOURCE_DIRECTORY }}
       run: |
-        sf project generate manifest --source-dir ${{ inputs.SOURCE_DIRECTORY }} --output-dir manifest       
+        sf project generate manifest --source-dir "$SOURCE_DIRECTORY" --output-dir manifest
     - name: Deploy to Environment
       shell: bash
+      env:
+        WAIT: ${{ inputs.WAIT }}
+        TEST_LEVEL: ${{ inputs.TEST_LEVEL }}
+        DRY_RUN: ${{ inputs.DRY_RUN }}
       run: |
         deployFlags=(
             --manifest manifest/package.xml
-            --wait ${{ inputs.WAIT }}
-            --test-level ${{ inputs.TEST_LEVEL }}
+            --wait "$WAIT"
+            --test-level "$TEST_LEVEL"
             --verbose
           )
-        if [ "${{ inputs.DRY_RUN }}" = "true" ]; then
+        if [ "$DRY_RUN" = "true" ]; then
           deployFlags+=( --dry-run )
         fi
         sf project deploy start "${deployFlags[@]}"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved every inputs.* expression out of the run: scripts in action.yml and into each step's env: block: SFDX_AUTH_URL, SOURCE_DIRECTORY, WAIT, TEST_LEVEL and DRY_RUN. The scripts now use them as double-quoted shell variables. The auth URL goes to the CLI via <(printf '%s\n' "$SFDX_AUTH_URL"). This keeps upstream's trailing newline from echo, and the secret is no longer written into the generated script. These are the same changes the previous harden made. Nothing was run or tested.

