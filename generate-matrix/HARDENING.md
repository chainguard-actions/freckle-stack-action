<!-- markdownlint-disable -->

# Hardening Report: freckle--stack-action--generate-matrix/v5.8.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **freckle--stack-action--generate-matrix/v5.8.2** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the expression ${{ inputs.find-options }} is placed straight into the run: script, unquoted: `find ${{ inputs.find-options }} -printf '"%f"\n' | sort -V | jq --slurp`. A caller who supplies shell metacharacters such as ;, $(...) or backticks can run any command they want. Move the input into an env: variable. Because the input is a list of find arguments separated by whitespace, expand it into an array with a shellcheck SC2086/SC2206 disable directive, e.g. `# shellcheck disable=SC2206` then `FIND_ARGS=($FIND_OPTIONS)` and `find "${FIND_ARGS[@]}" ...`.

Locations:

- `action.yml:26`

### github-env-injection (severity: high)

Fixed heredoc delimiter (case f): the step writes a multi-line value to $GITHUB_OUTPUT between the delimiters `stack-yamls<<EOM` and `EOM`, which never change. The value is the output of find, which runs with the caller-controlled inputs.find-options and working-directory, so it is workflow-controlled. If the value contains a line equal to EOM, the block ends early and every line after it is read as a new output entry. Generate the delimiter from a secure random source on every run, e.g. EOF="EOF_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')".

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

I moved inputs.find-options into the step's env: as FIND_OPTIONS. The step now splits it into a bash array with the quote-aware xargs method: it checks for an unmatched quote first, skips the split when the value is empty, uses xargs -r, and prints each argument with the shell's built-in printf. The array is then passed to find. Upstream pasted the expression straight into the script, so the shell honored quotes in it, and the default value relies on that (-name 'stack*.yaml'). The finding suggested an unquoted $VAR array instead, but that would keep the quotes as literal text, pass find a pattern that matches nothing, and break the default. I didn't follow that suggestion for this reason. The fixed EOM heredoc delimiter is now a random one generated from /dev/urandom on every run. The find | sort | jq pipeline is unchanged and still runs under the composite step's bash -eo pipefail. I haven't run the changed step.

