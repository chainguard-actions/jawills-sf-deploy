<!-- markdownlint-disable -->

# Hardening Report: jawills--sf-deploy/v0.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **jawills--sf-deploy/v0.5** was hardened automatically. 9 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Login to Environment' step puts an expression straight into the run: script: `sf org login sfdx-url --set-default --sfdx-url-file <(echo "${{ inputs.SFDX_AUTH_URL }}")`. The value is substituted before the shell runs, so a value with `"` or `$(...)` in it runs commands. Because this is a secret auth URL, putting it in the script text can also expose it. Fix: pass it through env (e.g. SFDX_AUTH_URL_INPUT: ${{ inputs.SFDX_AUTH_URL }}) and use `<(printf '%s' "$SFDX_AUTH_URL_INPUT")`.

Locations:

- `action.yml:41`

### script-injection (severity: high)

Rule (a): the 'Generate package.xml' step puts an expression straight into the run: script, unquoted: `sf project generate manifest --source-dir ${{ inputs.SOURCE_DIRECTORY }} --output-dir manifest`. Fix: move it to an env var and use it double-quoted ("$SOURCE_DIRECTORY").

Locations:

- `action.yml:45`

### script-injection (severity: high)

Rule (a): the 'Deploy to Environment' step puts several expressions straight into the run: script: `--wait ${{ inputs.WAIT }}`, `--test-level ${{ inputs.TEST_LEVEL }}` and `if [ "${{ inputs.DRY_RUN }}" = "true" ]; then`. Fix: route each input through env and use it double-quoted.

Locations:

- `action.yml:51`
- `action.yml:52`
- `action.yml:55`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.SFDX_AUTH_URL }}" appears directly in run: block of step "Login to Environment"; move to env: map

Locations:

- `action.yml:41`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.SOURCE_DIRECTORY }}" appears directly in run: block of step "Generate package.xml"; move to env: map

Locations:

- `action.yml:45`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.WAIT }}" appears directly in run: block of step "Deploy to Environment"; move to env: map

Locations:

- `action.yml:51`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.TEST_LEVEL }}" appears directly in run: block of step "Deploy to Environment"; move to env: map

Locations:

- `action.yml:52`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.DRY_RUN }}" appears directly in run: block of step "Deploy to Environment"; move to env: map

Locations:

- `action.yml:55`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8c6d1af..dbfff50 100644
--- a/action.yml
+++ b/action.yml
@@ -1,6 +1,5 @@
 name: Salesforce Metadata Deploy
 description: Builds and deploys metadata to a specified environment
-
 inputs:
   DRY_RUN:
     description: "Validate deploy and run Apex tests but don't save to the org."
@@ -26,10 +25,26 @@ inputs:
     description: "The auth url tied to your deployment environment"
     type: string
     required: true
-
 runs:
   using: "composite"
   steps:
     - name: Install Salesforce CLI
       shell: bash
       run: |
@@ -37,22 +52,30 @@ runs:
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

Moved inputs.SFDX_AUTH_URL, SOURCE_DIRECTORY, WAIT, TEST_LEVEL, DRY_RUN from run: scripts into step env: blocks and referenced them double-quoted. Auth URL now passed via <(printf '%s\n' "$SFDX_AUTH_URL_INPUT") (trailing newline kept to match upstream echo behavior). This re-applies the prior harden's changes.

