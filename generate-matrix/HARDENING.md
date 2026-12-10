<!-- markdownlint-disable -->

# Hardening Report: freckle--stack-action--generate-matrix/v5.8.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **freckle--stack-action--generate-matrix/v5.8.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): an expression is placed straight into the run: script of the 'Generate' step: `find ${{ inputs.find-options }} -printf '"%f"\n' | sort -V | jq --slurp`. The input text is pasted into the script before bash parses it, so a calling workflow can add shell metacharacters (`;`, `$(...)`, backticks) and run any command it likes. Fix: move the input into an env: variable. The value is a list of find(1) arguments, so expand it in a way that does not run shell code, for example a shellcheck-annotated array assignment `# shellcheck disable=SC2206` followed by `FIND_ARGS=($FIND_OPTIONS)`, then `find "${FIND_ARGS[@]}"`.

Locations:

- `action.yml:26`

### github-env-injection (severity: high)

Case (f): a multi-line write to $GITHUB_OUTPUT uses the fixed heredoc delimiter 'EOM' (`echo 'stack-yamls<<EOM'` ... `echo 'EOM'`). The value written between the delimiters is the output of `find` run with the untrusted input `inputs.find-options` (and inside `inputs.working-directory`), so file names in that directory are untrusted too. If any line of the value equals 'EOM', the block ends early and every line after it is read as a new output entry. Fix: build the delimiter from a secure random source on every run, e.g. `EOF="EOF_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')"`.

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

Moved inputs.find-options into env FIND_OPTIONS. Upstream pasted the expression straight into the script, so the shell honoured the quotes in it (the default is -name 'stack*.yaml'). To split it the same way, I used the quote-aware xargs split into a bash array: it has the empty-value guard, an unmatched-quote check and xargs -r, and nothing in the value gets evaluated. A plain unquoted array split would have kept the quote characters as part of the pattern, so the default would match no files. Replaced the fixed 'EOM' heredoc delimiter with a random one read from /dev/urandom on each run. The multi-line JSON value is written unchanged.

