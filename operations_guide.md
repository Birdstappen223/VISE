# VISE Operations Guide for AI Coding Agents

## Purpose

This guide defines how to inspect, reason about, modify, build, and
verify this VISE source tree on Windows.

The priority is correctness over speed. Never invent source details to
fill gaps. Treat the checked-out repository as the source of truth.

## 1. Repository and workspace rules

-   Work from the opened VISE repository root (`VISE-source`), unless
    the user explicitly identifies another checkout.
-   Before doing anything, confirm the workspace root and verify that
    expected paths exist.
-   Prefer paths relative to the repository root, such as:
    `plugins/vise-menu/src/trainer.cpp`
-   Do not convert Windows paths into Unix-style `/C:/...` paths.
-   Do not assume the Desktop checkout and the VILauncher
    runtime/repository under `%LOCALAPPDATA%` are the same tree. Ask or
    verify before switching between them.
-   Never silently edit a different checkout from the one the user is
    testing.
-   Do not change file permissions, source-control state, or attributes
    unless the user explicitly asks.

## 2. Mandatory source-inspection rules

Before proposing or making a code change:

1.  Locate the relevant symbol with a repository search.
2.  Read the actual implementation and its declaration.
3.  Read the directly related call sites and state/data structures.
4.  Check nearby helper functions and relevant lifecycle/cleanup paths.
5.  Report the exact files and symbols inspected.

A search result is not a substitute for reading the implementation. A
filename appearing in search results does not prove its contents were
read.

If a file-reading tool fails: - Do not claim the file was read. - Do not
invent the missing code. - Try a verified repository-relative path. - If
necessary, use a Windows-compatible shell command to print a narrow
range of lines. - If access still fails, stop and tell the user exactly
which operation failed and what output was returned.

## 3. Windows command-line rules

This project is being worked on in Windows. Do not assume the shell is
Bash, WSL, or a Unix environment.

The observed Qwen Code shell behaved like Windows CMD: commands such as
`head` and `grep` were not recognized. Do not use Unix pipelines or
utilities unless their availability has first been verified.

Preferred search command (if `rg` is available):

``` cmd
rg -n "advance_npc_spawn" plugins/vise-menu/src
```

CMD-compatible search fallback:

``` cmd
findstr /S /N /C:"advance_npc_spawn" plugins\vise-menu\src\*.cpp plugins\vise-menu\src\*.hpp
```

CMD-compatible file listing:

``` cmd
dir plugins\vise-menu\src\trainer.cpp
```

For a specific line range, explicitly invoke PowerShell rather than
assuming the current shell is PowerShell:

``` cmd
powershell -NoProfile -Command "Get-Content 'plugins/vise-menu/src/trainer.cpp' | Select-Object -Skip 18520 -First 40"
```

Use repository-relative paths where possible. Quote paths containing
spaces.

## 4. Evidence-first coding

-   Never fabricate function names, class members, fields, constants,
    offsets, native hashes, or file locations.
-   Never assume a function exists because a previous assistant
    mentioned it. Verify it in the current checkout.
-   Distinguish clearly between:
    -   **Verified:** directly confirmed in source or build output.
    -   **Inference:** a reasoned possibility not yet confirmed.
    -   **Unknown:** information not available from inspected source.
-   When citing code, include the file path and line number when
    available.
-   When describing a function, use its exact signature from the source.
-   If search results show multiple definitions or declarations, inspect
    all relevant matches before deciding which one is active.
-   Do not present pseudocode as existing project code.

## 5. Understand dependencies before editing

For any proposed change, inspect:

-   The function implementation.
-   Its declaration in the relevant header.
-   All call sites.
-   The state members and structures it reads or writes.
-   Related initialization, tick/update, cleanup, and deletion paths.
-   Error handling and asynchronous state transitions.
-   Existing patterns in nearby code that solve a similar problem.

For entity or NPC lifecycle changes, specifically trace: - Creation and
successful-spawn handling. - Registration/tracking of created
entities. - Validity checks and stale-handle behavior. -
Removal/deletion behavior. - Cleanup when entities disappear or become
invalid. - Whether any game native is unsafe after an entity handle
becomes invalid.

Do not add duplicate state or cleanup logic without first checking
existing mechanisms.

## 6. Safe editing procedure

Before editing:

1.  Summarize the problem and the evidence supporting it.
2.  Identify the exact files and functions that need changes.
3.  Explain the intended change briefly.
4.  Check whether the user has uncommitted work; never overwrite or
    revert it.
5.  Make the smallest change that addresses the verified problem.

After editing:

1.  Re-read the changed section.
2.  Check the diff.
3.  Search for affected declarations and call sites.
4.  Look for compile errors caused by mismatched signatures, missing
    declarations, or incorrect types.
5.  Do not claim the change is complete until verification has actually
    run.

Never run destructive Git commands such as `reset --hard`, `clean -fd`,
or broad checkout/revert commands unless the user explicitly requests
them and understands the consequences.

## 7. Build and test discipline

-   Use the repository's existing build instructions and configured
    build directory.
-   Do not invent a build command or project configuration. Inspect the
    repository and existing build setup first.
-   Build the narrowest relevant target when possible.
-   Report the exact command, whether it completed, and the relevant
    errors or success result.
-   A successful compile does not prove runtime behavior.
-   Do not claim an in-game fix without an actual user test.
-   Do not launch, modify, or overwrite the user's live game
    installation without explicit permission.

## 8. Large-file and context management

Some VISE source files are large. Do not dump entire files into the
conversation unless necessary.

Instead: - Search for the exact symbol. - Read a focused line range
around each match. - Expand the range when the function depends on
nearby code. - Inspect declarations and call sites separately. - Keep a
short evidence summary containing paths, symbols, and line numbers. - If
output is truncated or saved to a temporary file, do not pretend the
omitted content was reviewed. Read the relevant section directly.

## 9. Tool-call and path troubleshooting

If a file tool reports `File not found` for a path such as `/C:/...`:

1.  Treat that as a possible path-format/tool integration problem, not
    proof that the file is absent.
2.  Confirm the workspace root.
3.  Retry with a repository-relative path, for example:
    `plugins/vise-menu/src/trainer.cpp`
4.  If that fails, verify the file using `dir` or `rg`.
5.  If the shell can read the file but the file-reading tool cannot,
    report that the shell path works and the file tool path handling
    appears broken.
6.  Do not repeatedly retry the same malformed path.

If a shell command fails because `head`, `grep`, or another Unix command
is unavailable, switch to CMD-compatible commands or explicitly invoke
PowerShell. Do not combine commands from different shells without making
the shell explicit.

## 10. Required response format for code tasks

Before editing, provide:

-   **Verified facts:** what the source actually shows.
-   **Relevant files:** paths and symbols inspected.
-   **Problem:** what is wrong, separating facts from hypotheses.
-   **Plan:** the smallest proposed change.

After editing, provide:

-   **Changed files:** exact paths.
-   **Changes:** concise description.
-   **Verification:** searches, diff checks, build/test results actually
    completed.
-   **Remaining uncertainty:** anything that still needs runtime testing
    or user confirmation.

If evidence is insufficient, ask for the missing file, output, or test
result instead of guessing.

## 11. Project-specific caution

VISE interacts with a game runtime and native functions. Incorrect
assumptions about entity handles, memory layouts, task tokens, offsets,
or native calls can cause crashes or corrupted behavior.

For low-level runtime work: - Verify offsets, hashes, layouts, and ABI
assumptions against the current source or authoritative project
references available in the repository. - Do not invent or extrapolate
memory layouts. - Treat stale entity handles and asynchronous operations
as potentially unsafe until the existing code proves otherwise. -
Preserve existing compatibility and lifecycle conventions. - Make one
logically isolated change at a time and let the user build/test before
proceeding.

## Final rule

If you cannot read the relevant source, say so. If you cannot verify a
claim, label it as unverified. Never make up code to keep the task
moving.
