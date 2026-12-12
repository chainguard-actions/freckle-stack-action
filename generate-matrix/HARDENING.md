<!-- markdownlint-disable -->

# Hardening Report: freckle--stack-action--generate-matrix/v5.8.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **freckle--stack-action--generate-matrix/v5.8.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the expression `${{ inputs.find-options }}` is pasted straight into the run: script as `find ${{ inputs.find-options }} -printf '"%f"\n' | sort -V | jq --slurp`. Because it is substituted into the script text, a caller-supplied value can add shell metacharacters and run arbitrary commands. Fix: pass it through an env var. If it is meant to be a list split on whitespace, expand it into an array with a shellcheck SC2086/SC2206 disable directive.

Locations:

- `action.yml:25`

### github-env-injection (severity: high)

Case (f): output from a command built from the untrusted input inputs.find-options (find's results, i.e. filenames that may be attacker-controlled, piped into jq) is written to $GITHUB_OUTPUT between the fixed heredoc delimiter 'EOM' (`echo 'stack-yamls<<EOM'` ... `echo 'EOM'`). A filename or value that produces a line equal to 'EOM' ends the block early, and every line after it is read as a new output entry. Fix: generate the delimiter from /dev/urandom or openssl rand on every run.

Locations:

- `action.yml:24`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.find-options }}" appears directly in run: block of step "Generate"; move to env: map

Locations:

- `action.yml:26`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection

**Notes:**

Moved inputs.find-options into env FIND_OPTIONS and split it into an array with the quote-aware xargs split (upstream pasted the expression, so quotes such as -name 'stack*.yaml' were honored by the shell), including the unmatched-quote check and empty guard. Replaced the fixed 'EOM' heredoc delimiter with a random per-run delimiter from /dev/urandom; the multi-line JSON value is written unchanged.

