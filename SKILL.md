---
name: filekeeper
description: Use for file reads, searches and edits that leave an audit trail — bounded reads, guarded writes, journaled undo — through the filekeeper MCP server or the `keeper` CLI. Do NOT use for git operations, build commands or structural code queries.
version: 0.1.9
author: sangingeum
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [File Operations, MCP, Editing, Audit Trail]
    related_skills: []
---

# filekeeper — file operations with a journal

filekeeper gives an agent file I/O with two properties a bare `open()` does not
have: every mutation is journaled with an `operation_id` and an undo, and every
write can be guarded against the file changing underneath it. The MCP server is a
thin adapter — every tool delegates to the Core library, so a tool call and the
`keeper` CLI behave identically.

## The surface

Read-only: `workspace_list`, `workspace_info`, `file_read`, `file_read_many`,
`directory_list`, `file_info`, `file_search`, `content_search`, `history_list`,
`history_get`, `history_diff`.

Mutating: `file_create`, `file_write`, `file_copy`, `file_move`, `file_delete`,
`directory_create`, `directory_delete`, `file_replace_text`,
`file_replace_lines`, `file_insert_lines`, `file_delete_lines`,
`file_apply_patch`, `undo_operation`, `undo_last`.

## Choosing the read — the part that decides what a session costs

A read costs two things: the round trip that carries the call, and the content
that enters the context. Only the first is saved by batching. Choose by shape:

| Shape | Tool |
|---|---|
| several small files, read once, the same line range is fine for all | `file_read_many` (up to 32 paths, ONE shared `start_line`/`end_line`, `max_bytes_per_file`) |
| one file, or files that need different ranges | `file_read` per file, batched in one turn when the runtime allows it |
| one large document | map it first — `content_search` for its headings — then read the section's line range |
| the same file twice | don't; keep its `content_hash` from `file_info` and reuse it as the guard |
| find text, not a file | `content_search` (literal by default, `regex: true` for a pattern) |
| find a path | `file_search` (glob, one directory) or `directory_list` |

Rules that hold:

- `file_read_many` reports each path's own ok/error, so one missing file does
  not hide the others; more than 32 paths is refused with `LIMIT_EXCEEDED`, never
  silently truncated.
- Its line range is SHARED: asking for head-of-file from six modules is one
  call; asking for three different ranges is three calls (or one wider range).
- A big document is not a batching problem. Thirty-two full files in one result
  is a context blowout that costs more than the calls it saved; a ranged read
  after a heading search is the cheaper path.
- Batching several independent reads into one turn already saves the round trip
  on hosts that support it. `file_read_many` is what makes that saving
  independent of the host's willingness to batch.

## Paths

- Paths are workspace-relative. Absolute paths are accepted only when they
  resolve inside the selected workspace. With `--root /`, a relative path
  resolves from the filesystem root, so a bare project file name becomes a path
  at the root of the machine — pass an absolute path when you mean a tree.
- Line numbers are 1-based and inclusive, and an out-of-range reference is
  refused, never clamped. Append with `position: "end"`.
- A result reports the path workspace-relative with the leading separator
  stripped; put it back before reusing it.

## Guarded writes

- Every mutating tool returns the Core `operation_id` and `undo_available`;
  `operation_id` is `null` on a dry run.
- `expected_hash` (whole file, from `file_info` or `file_read`) and
  `expected_content` (the exact text of the edited region) are the guards. Pass
  at least one on content you did not just read. A mismatch is refused, not
  applied on top.
- `dry_run` validates every guard and writes nothing; it is available on every
  mutating tool.
- `file_create` refuses an existing path — use `file_write` to replace.
- `file_replace_text` takes `old`, `new` and an explicit `match` policy
  (`first` or `all`) and reports the matching stage (`exact` or `normalised`).
  A match spanning a closing markup tag can come back `NO_MATCH`; use
  `file_replace_lines` with a 1-based range for those edits.
- Destructive tools state their scope in their description. Recursive directory
deletion requires both `recursive` and `confirm_recursive`.
- `i_accept_secret_write_risk` is the only way past the credential-shaped write
  refusal; the override records a warning in the result.

## Undo

Undo is a guard, not a time machine: `undo_operation` refuses with
`UNDO_CONFLICT` once the path has changed since the operation. That refusal is
correct — read the file again and decide. For a tracked file, `git checkout --`
is the honest restore when you were probing.

## Limits

| Bound | Value |
| ----- | ----- |
| paths in `file_read_many` | 32 |
| patch size | 1 MiB |
| requested search results | 200 |
| requested directory entries | 1000 |
| requested history entries | 200 |

A bounded result reports `truncated`; it never claims to be complete when it is
not. Core's own configurable limits (`max_read_bytes`, `max_write_bytes`, and
friends) still apply.

## Errors

Errors carry a code (`PATH_NOT_FOUND`, `LIMIT_EXCEEDED`, `NO_MATCH`,
`INVALID_ARGUMENT`, `UNDO_CONFLICT`, `SENSITIVE_PATH_REFUSED`, …) and structured
`details`. A refusal names what it refused and why; a raised unexpected
exception is the server's own defect, so do not retry it in a loop — take the
read or write you need through the next tool in the table above.
