<!-- markdownlint-disable -->

# Hardening Report: jawills--sf-deploy/v2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **jawills--sf-deploy/v2.0** was hardened automatically. 17 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Login to Environment' step puts an input expression straight into the run script: `sf org login sfdx-url --set-default --sfdx-url-file <(echo "${{ inputs.SFDX_AUTH_URL }}")`. Pass it through an env var and reference it quoted as "$SFDX_AUTH_URL".

Locations:

- `action.yml:71`

### script-injection (severity: high)

Rule (a): the 'Generate package.xml' step puts an input expression straight into the run script, unquoted: `sf project generate manifest --source-dir ${{ inputs.SOURCE_DIRECTORY }} --output-dir manifest`.

Locations:

- `action.yml:76`

### script-injection (severity: high)

Rule (a): the 'Start deployment' step puts several input expressions straight into the run script: `if [ -n "${{ inputs.MANIFEST_PATH }}" ]`, `manifest="${{ inputs.MANIFEST_PATH }}"`, `--test-level ${{ inputs.TEST_LEVEL }}`, `if [ "${{ inputs.DRY_RUN }}" = "true" ]`, `deployFlags+=( --job-id ${{ inputs.DEPLOYMENT_ID }} )` and `--post-destructive-changes "${{ inputs.POST_DESTRUCTIVE_CHANGES }}"`.

Locations:

- `action.yml:80`

### script-injection (severity: high)

Rule (a): the 'Resume Deployment' step puts an input expression straight into the run script, unquoted: `sf project deploy resume -i "$(cat deployment-id.txt)" --wait ${{ inputs.WAIT }} --json > resume-result.json`.

Locations:

- `action.yml:109`

### github-env-injection (severity: high)

Case (f): the 'Resume Deployment' step writes deployment_id, deploy_status, tests_run, tests_failed and apex_org_wide_coverage_percent to $GITHUB_OUTPUT between a fixed heredoc delimiter, 'EOF' (`echo "deployment_id<<EOF"; echo "$deployment_id"; echo "EOF"`, and so on). These values come from CLI JSON output (resume-result.json / deployment-id.txt) produced by commands run with workflow-controlled inputs. A value containing a line equal to 'EOF' could end the block early and add extra outputs. Use a delimiter generated from /dev/urandom on every run, or strip newlines with printf '%s' | tr -d '\n\r'.

Locations:

- `action.yml:222`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.SFDX_AUTH_URL }}" appears directly in run: block of step "Login to Environment"; move to env: map

Locations:

- `action.yml:71`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.SOURCE_DIRECTORY }}" appears directly in run: block of step "Generate package.xml"; move to env: map

Locations:

- `action.yml:76`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.MANIFEST_PATH }}" appears directly in run: block of step "Start deployment"; move to env: map

Locations:

- `action.yml:80`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.MANIFEST_PATH }}" appears directly in run: block of step "Start deployment"; move to env: map

Locations:

- `action.yml:81`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.TEST_LEVEL }}" appears directly in run: block of step "Start deployment"; move to env: map

Locations:

- `action.yml:87`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.DRY_RUN }}" appears directly in run: block of step "Start deployment"; move to env: map

Locations:

- `action.yml:92`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.DEPLOYMENT_ID }}" appears directly in run: block of step "Start deployment"; move to env: map

Locations:

- `action.yml:95`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.DEPLOYMENT_ID }}" appears directly in run: block of step "Start deployment"; move to env: map

Locations:

- `action.yml:96`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.POST_DESTRUCTIVE_CHANGES }}" appears directly in run: block of step "Start deployment"; move to env: map

Locations:

- `action.yml:98`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.POST_DESTRUCTIVE_CHANGES }}" appears directly in run: block of step "Start deployment"; move to env: map

Locations:

- `action.yml:99`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.WAIT }}" appears directly in run: block of step "Resume Deployment"; move to env: map

Locations:

- `action.yml:108`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index eaaa91c..5323041 100644
--- a/action.yml
+++ b/action.yml
@@ -39,7 +39,6 @@ inputs:
   DEPLOYMENT_ID:
     description: "The deployment id from a validation/ dry run."
     type: string
-
 outputs:
   deployment_id:
     description: "Salesforce deployment job id."
@@ -56,10 +55,26 @@ outputs:
   apex_org_wide_coverage_percent:
     description: "Approximate org-wide line coverage percent from deploy codeCoverage rows (empty if not available)."
     value: ${{ steps.deploy_resume.outputs.apex_org_wide_coverage_percent }}
-
 runs:
   using: "composite"
   steps:
     - name: Install Salesforce CLI
       shell: bash
       run: |
@@ -67,45 +82,57 @@ runs:
         sf --version
     - name: Login to Environment
       shell: bash
+      env:
+        SFDX_AUTH_URL: ${{ inputs.SFDX_AUTH_URL }}
       run: |
-        sf org login sfdx-url --set-default --sfdx-url-file <(echo "${{ inputs.SFDX_AUTH_URL }}")
+        sf org login sfdx-url --set-default --sfdx-url-file <(echo "$SFDX_AUTH_URL")
     - name: Generate package.xml
       if: ${{ inputs.MANIFEST_PATH == '' }}
       shell: bash
+      env:
+        SOURCE_DIRECTORY: ${{ inputs.SOURCE_DIRECTORY }}
       run: |
-        sf project generate manifest --source-dir ${{ inputs.SOURCE_DIRECTORY }} --output-dir manifest
+        sf project generate manifest --source-dir "$SOURCE_DIRECTORY" --output-dir manifest
     - name: Start deployment
       shell: bash
+      env:
+        MANIFEST_PATH: ${{ inputs.MANIFEST_PATH }}
+        TEST_LEVEL: ${{ inputs.TEST_LEVEL }}
+        DRY_RUN: ${{ inputs.DRY_RUN }}
+        DEPLOYMENT_ID: ${{ inputs.DEPLOYMENT_ID }}
+        POST_DESTRUCTIVE_CHANGES: ${{ inputs.POST_DESTRUCTIVE_CHANGES }}
       run: |
-        if [ -n "${{ inputs.MANIFEST_PATH }}" ]; then
-          manifest="${{ inputs.MANIFEST_PATH }}"
+        if [ -n "$MANIFEST_PATH" ]; then
+          manifest="$MANIFEST_PATH"
         else
           manifest="manifest/package.xml"
         fi
         deployFlags=(
             --manifest "$manifest"
-            --test-level ${{ inputs.TEST_LEVEL }}
+            --test-level "$TEST_LEVEL"
             --verbose
             --async
             --json
           )
-        if [ "${{ inputs.DRY_RUN }}" = "true" ]; then
+        if [ "$DRY_RUN" = "true" ]; then
           deployFlags+=( --dry-run )
         fi
-        if [ -n "${{ inputs.DEPLOYMENT_ID }}" ]; then
-          deployFlags+=( --job-id ${{ inputs.DEPLOYMENT_ID }} )
+        if [ -n "$DEPLOYMENT_ID" ]; then
+          deployFlags+=( --job-id "$DEPLOYMENT_ID" )
         fi
-        if [ -n "${{ inputs.POST_DESTRUCTIVE_CHANGES }}" ]; then
-          deployFlags+=( --post-destructive-changes "${{ inputs.POST_DESTRUCTIVE_CHANGES }}" )
+        if [ -n "$POST_DESTRUCTIVE_CHANGES" ]; then
+          deployFlags+=( --post-destructive-changes "$POST_DESTRUCTIVE_CHANGES" )
         fi
         sf project deploy start "${deployFlags[@]}" > run.json
         jq -r '.result.id' run.json > deployment-id.txt
     - name: Resume Deployment
       id: deploy_resume
       shell: bash
+      env:
+        WAIT: ${{ inputs.WAIT }}
       run: |
         set +e
-        sf project deploy resume -i "$(cat deployment-id.txt)" --wait ${{ inputs.WAIT }} --json > resume-result.json
+        sf project deploy resume -i "$(cat deployment-id.txt)" --wait "$WAIT" --json > resume-result.json
         resume_rc=$?
         set -e
 

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, prior-fix

**Notes:**

I fixed all the findings in action.yml.

- **Script injection:** I moved every input expression out of the run: scripts and into each step's env: block. That covers SFDX_AUTH_URL, SOURCE_DIRECTORY, MANIFEST_PATH, TEST_LEVEL, DRY_RUN, DEPLOYMENT_ID, POST_DESTRUCTIVE_CHANGES and WAIT. Each one is now used as a double-quoted shell variable. This is the same change the previous harden made.
- **Output injection:** The 'Resume Deployment' step used a fixed 'EOF' delimiter when writing its outputs to $GITHUB_OUTPUT. It now uses a delimiter drawn from /dev/urandom on every run. I kept the heredoc form and left the output values as they were.

One behaviour change: SOURCE_DIRECTORY, TEST_LEVEL, WAIT and DEPLOYMENT_ID were unquoted in upstream's script and are now quoted. I treated each as a single value (a path, a choice, a number, an ID), so they no longer split on spaces. A source directory whose path contains a space now works as one argument. Nothing was run or tested.

