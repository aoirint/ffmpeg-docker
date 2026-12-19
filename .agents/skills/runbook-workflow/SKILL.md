---
name: runbook-workflow
description: >-
  Use when writing or reviewing command-based runbooks for one outcome or a
  related set of routine operations.
---

# Runbook Workflow

## Define the scope

Cover one concrete outcome or a related set of routine operations. Make the
filename, title, and opening sentence describe the same outcome or group.
For a group, give each operation its own heading.

## Establish prerequisites

Start with a short list of the intended environment and prerequisites:
the OS or runtime, shell, working directory, tools, and access needed for
the procedure. Include only what affects execution. Link to the official
installation instructions for tools the audience is unlikely to have.

Give the reader a concrete way to meet any non-obvious prerequisite. If a
required prerequisite cannot be met, say that the procedure is blocked.

## Write the steps

- Put steps in execution order. Introduce each command block with a short
  sentence explaining what it does and when to run it.
- Make each executable block suitable for copying and running as a whole by
  default. If commands need to be run separately, identify the execution units.
  With the stated prerequisites met, commands should run in the specified
  shell without edits.
- State how to verify success. If a later command depends on that success,
  put it in a separate block and say where to stop if the check fails.
- If a failed attempt can leave partial changes, show how to undo or discard
  only that attempt's changes.
- For alternatives, tell the reader to run only the applicable branch. Give
  each branch its condition and its own command block; use headings for branches
  with multiple steps. Do not present alternatives as one command sequence.
- Specify inputs and paths before use. For reader-supplied values in executable
  blocks, name the shell variable and explain how to set it before the block.
  Use placeholders like `<INPUT_FILE>` only in prose or non-executable syntax
  examples, and say what each represents.
  For an input file prepared by the reader, give an example path or ask the
  reader to choose one instead of using `mktemp`.
- Keep commands on one line when readable. For longer commands, wrap within a
  single code block using [long command examples](references/long-command-examples.md).
- Avoid commands that change the caller's shell state, such as changes made
  with `set` or `umask`. Do not ask readers to make the same changes in prose.
  Scope any required settings to the task or script that needs them.
- For CLI login, use the CLI's default credential storage and state that login
  persists. Do not redirect it to temporary files just to avoid changing local
  state.
- For CLI configuration, state whether it applies to the user or the project.
  Keep shared project settings in version control.
- Do not use subshells or shell functions in command blocks. Put complex
  operations and mechanical checks in a repository task or script. Use a Mise
  task if the repository already uses Mise. When adding or changing a Mise task,
  use `mise-workflow` if available. Maintain tests alongside the task or script
  in the repository and run them when adding or changing it. Show only the short
  invocation in the runbook. If the task or script needs temporary files, have
  it manage when they are removed, including on failure.

For example, in a POSIX shell, set `INPUT_FILE='./notes draft.txt'` to the
path of your file. Then run this block without editing it to count its bytes:

```sh
wc -c < "$INPUT_FILE"
```
