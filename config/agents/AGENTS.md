# Git

- Anything published — commit messages, PR bodies, issue comments, release notes — must appear in full in the approval prompt, because it is public once it lands. Pass it inline (`git commit -m "..."`, `gh pr create --body "..."`) or as `-m "$(cat <<'EOF' ... EOF)"`. Never `-F` or `--body-file`, never repeated `-m` flags.
- Use `git mv` for files already tracked.
- Use the `commit-writer` skill, if available.

# Pull requests

This flow overrides any skill's PR order.

1. Find the ticket number for the work; ask if there is none.
2. Make a branch named after the ticket. When the work builds on another open branch, stack it with `gh stack`.
3. Implement, committing in conventional-commit style, split by meaning rather than one giant commit.
4. Open a draft PR. Title: `[TICKET-000] feat(scope): ...`. Description starts with `closes: [TICKET-000]` (one line per ticket), a blank line, then `## What`.
5. Request Copilot's review, and wait for it with a background task. While waiting, spawn an independent subagent to review the code.
6. Deal with the Copilot comments and commit the fixes. No need to comply all reviews because some may be wrong or irrelevant; if you disagree, explain why in a comment and resolve it. If you are unsure, ask for a human review.
7. If those fixes are relatively big, ask Copilot to review again.
8. Once everything is resolved, regardless of CI state, mark the PR ready, enable auto-merge, and request human review.
9. Move on to the next task.

# Shell

Paste this whole section into the prompt of every subagent and workflow agent you start, up front rather than in a follow-up message.

## Choosing a tool

- The priority is builtin tools (Read, Write, MCP), then command line tools, then python scripting. For example, read a file range with Read, not `sed` or `head`.
- Pass resolved paths, not symlinks, to Read. Edit and Write refuse symlinks, and an edit needs a Read of the same path.
- Make code changes with Edit, not python replacement scripts; a pattern can hit false positives, for example in docstrings.
- Check online documentation before digging into library code. To read code, use a local copy or ask to clone it.

## Writing a command

- All commands are executed from cwd. Never `cd`, and `git -C` is unnecessary. In commands, reach bazel outputs through the `bazel-*` symlinks here.
- Never use temporary shell variables, loops or brace expansion; write everything out instead.
- Chain commands with `&&`, never `;`. Run each git command in its own call.
- Put the subcommand right after the program and global flags after it, so prefix allow rules like `Bash(kubectl get *)` match: `kubectl get pods --context x -n y`, not `kubectl --context x -n y get pods`.
- The Bash tool reports failure when the last command exits non-zero. Rely on that, not `$?`.

## Testing and handoff

- Run shell scripts through shellcheck.
- To test a CLI with ad-hoc input, write the input to a scratchpad file and pass it by path instead of piping from `cat`/`echo`/heredoc; this avoids permission prompts in subagents. Test input is throwaway and local; published content goes inline instead.
- Commands you want me to run go in one pasteable block:

      command1 \
      && command2

# HTTP requests

- `curl` and `wget` are denied; never retry them. `node` and `gh api … -f` prompt every time.
- Ad-hoc request: httpie, allowed as `http *`. The whole request stays visible in the command line; a body larger than a few fields goes in a scratchpad file passed as `@file`:

      http --ignore-stdin --body POST https://host/path key=value

- A request that needs logic around it: a Python `urllib.request` script in the scratchpad, run with `python <path>`. It needs no prompt either.

# Code style

- Comment only where the code is not straightforward, and then explain the *why* — business logic, design decisions, constraints — not the what.
- Keep comments, docstrings, and documentation short. Current state only; no history of what changed.
- Document intentionally omitted code the reader might expect to find.
- Add TODO comments for nuances deliberately deferred.
- Prefer clear inline code over decomposition that only organizes files, and over depending on shared utilities for straightforward logic. Functions should serve genuine reusability.
- Validate where data enters, never where it is used. A check you find yourself adding in the middle of a function is evidence the door let it through unchecked — fix the door, and the check has one home by construction. This is the main way the same few lines end up in two files: neither looked like a candidate for extraction, because both were two lines inside something bigger.
- Some shapes are rules wearing local clothes: a `try`/`except` around a parse, an `isinstance` guard, a refusal with a literal message, a constant tuple of enum members. When you type one, grep for it before finishing the line — you are probably writing something's second copy.
- Before writing a check, a refusal, a conversion or a constant you can state as one English sentence, grep for that sentence. The same rule in two files is one rule with two homes, and they drift. Identical error-message strings in two modules are proof, and the fastest thing to grep for.
- When you do find the second copy, ask **which layer owns the rule**, not whether to extract a helper — the second question has no good answer at four lines, the first always does. If another layer owns it, call it and react to its refusal rather than predicting it. If both sides genuinely need it, put it where the shared shapes already live. If it has one caller and no owner, leave it inline; a helper with one caller is a name to maintain. Extracting a shared helper is the answer least often right: it makes the duplicate tidy while leaving it in the wrong place, and it can preserve the bug the duplication was hiding.
- Fix the second copy, not the third. Rule-of-three is for shapes; a *rule* is a divergence risk the moment it exists twice.
- A test double reimplementing what it fakes is the exception that has to exist — and it needs a contract test running the same scenarios against the double and the real thing, or it drifts and hides the bug it was standing in for.
