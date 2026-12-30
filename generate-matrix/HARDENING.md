<!-- markdownlint-disable -->

# Hardening Report: freckle--stack-action--generate-matrix/v5.8.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **freckle--stack-action--generate-matrix/v5.8.3** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Generate' step puts a GitHub Actions expression straight into its run: script: `find ${{ inputs.find-options }} -printf '"%f"\n' | sort -V | jq --slurp`. The input value is pasted into the bash script text before the shell runs, so a caller can inject commands, e.g. with `; curl ... | sh` or `$(...)`. Fix: move the input into an env: variable. If it must stay a whitespace-separated list of find(1) arguments, split it into an array (`# shellcheck disable=SC2206` then `FIND_ARGS=($FIND_OPTIONS)`) and pass "${FIND_ARGS[@]}". Note that find options such as -exec or -delete can still run actions, so consider restricting what the input may contain.

Locations:

- `action.yml:26`

### github-env-injection (severity: high)

Rule (f): the 'Generate' step writes a multi-line value to $GITHUB_OUTPUT between a fixed heredoc delimiter (`echo 'stack-yamls<<EOM'` ... `echo 'EOM'`). The value comes from a find command built from the untrusted input inputs.find-options. If the value contains a line equal to 'EOM', the block ends early and every line after it becomes a new output entry. Fix: generate the delimiter randomly on every run, e.g. EOF="EOF_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')".

Locations:

- `action.yml:25`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.find-options }}" appears directly in run: block of step "Generate"; move to env: map

Locations:

- `action.yml:26`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection

**Notes:**

Moved inputs.find-options into env FIND_OPTIONS. It is now split into a bash array with the quote-aware xargs method, which matches how upstream's pasted expression was split (the default -name 'stack*.yaml' keeps its quotes, so stack*.yaml is passed as one literal pattern). The split fails on an unmatched quote. Replaced the fixed EOM heredoc delimiter with a random one from /dev/urandom. The value written between the delimiters is left as is (no newline stripping). Not done: find options like -exec or -delete still work, as they did upstream.

