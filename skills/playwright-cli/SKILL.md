---
name: playwright-cli
description: Drive a local browser with Playwright CLI. Use when a task needs signed-in Chrome or Edge, a separate session per Claude, Codex, or OpenCode thread, parallel browser sessions, a fresh isolated browser, or a tab group left behind after detach, even if the user only says "open it in my browser" or "the approval dialog keeps popping up". Not for writing Playwright Test specs as the whole task.
license: Apache-2.0
allowed-tools: Bash(playwright-cli:*) Bash(npx playwright:*) Bash(npx --no-install playwright:*)
---

# Playwright CLI

Use Playwright CLI for local browser automation. A signed-in Chrome or Edge profile can host many sessions, and each session owns its tabs and its tab group. A fresh `open` session is a separate browser, and it is the right tool when the task must not touch the signed-in profile.

## Signed-in Chrome or Edge

1. Use the workspace launcher when the workspace documents one. Look in `docs/agents/playwright-cli.md`, then in a Playwright CLI section of `AGENTS.md` or `CLAUDE.md`. Run the command written there, with the task directory as the working directory. Profile directory names, user-data paths, and vault items stay in that file. Leave them out of this skill, commits, and the reply.
2. When none of those files documents a launcher, run the bundled helper. Resolve `scripts/attach.py` from this skill folder and run it with the task directory as the working directory. Pass `--browser chrome` or `--browser edge`, and a `--task` label that names the harness and the thread (`claude-…`, `codex-…`, or `opencode-…`). Pass `--profile` only when the task names a profile directory such as `Default` or `Profile 2`. The helper adds a random suffix so two threads that share a label stay independent.

   ```bash
   python3 -B "<skill-dir>/scripts/attach.py" --browser chrome --task claude-calendar
   ```

3. Give each Claude, Codex, or OpenCode thread its own attachment. Run the launcher once for that thread. A follow-up in the same thread reuses the printed session name. Running the helper again mints a new name and leaves the previous group behind. Another thread gets its own attachment, even in the same workspace.
4. Reuse the printed session name and the original working directory on every command. The CLI looks upward from the current directory for a `.playwright` folder, at most 10 levels, and sessions that resolve to different roots are not the same store. With no `.playwright` marker they share one default store, so `list` from another directory can still show the session. Snapshots and console logs are written under the current directory's `.playwright-cli`, so leaving the launch directory reads and writes a different folder. If the launcher prints a working directory, use that one.

   ```bash
   playwright-cli "-s=$session" tab-new https://calendar.example
   ```

5. Confirm the requested page by reading a title, a heading, or an account identifier from the snapshot or from `--raw eval`. Quote that text. A changed URL is not the check.
6. For a group this task owns, run this on success and on error:

   ```bash
   playwright-cli "-s=$session" detach --close-tabs
   ```

   Attach opens a blank connection tab inside a new tab group. Plain `detach` disconnects and leaves that blank tab and the group behind. `--close-tabs` closes the session's tabs, including the blank one, so the group goes away. It leaves every other session's tabs alone and leaves the profile signed in. A failed command still gets this cleanup before you return.

   When the user asks to keep a result open, or they shared a pre-existing tab, close only the other tabs this task created (`tab-list`, then `tab-close` by index, including the initial blank tab when that is not the kept page). Then plain `detach`, without `--close-tabs`. `--close-tabs` would close the kept tab as well.

   Leave the profile signed in. `close`, `close-all`, `kill-all`, and clearing cookies tear down more than this task's group.

   `detach --close-tabs` is in Playwright CLI 0.1.25 and later. If `playwright-cli --help detach` does not list it, the installed CLI will not remove the group. Say that, and do not report plain `detach` as cleanup.

If the approval dialog appears on every attach, diagnose it with a token fingerprint. The steps are in [session management](references/session-management.md). Never print, snapshot, or quote the profile token.

## Open a fresh browser for testing

For tasks that need clean browser state, generate a new session name and use `open`. Keep that name and the working directory for every command in the task, and end with `close`.

```bash
session="chrome-check-layout-$(uuidgen | tr -d '-' | cut -c1-12)"
playwright-cli "-s=$session" open --browser=chrome
# Same -s and same directory for the rest of the task.
playwright-cli "-s=$session" close
```

Use `--browser=msedge` for an independent Edge browser. This path does not attach to the signed-in profile and does not use `detach`.

## Inspect only what the task needs

Use `find` for a targeted search, `snapshot <target>` or `snapshot --depth=3` for a smaller tree, and `--raw eval` for a small structured result such as a title or an account name. Read the relevant lines of a snapshot file. Use `playwright-cli --help <command>` for syntax.

- [Session management](references/session-management.md) covers launcher choice, approval-prompt diagnosis, token fingerprints, and persistent test profiles.
- [Playwright tests](references/playwright-tests.md) and [test generation](references/test-generation.md) cover running or writing tests once a session exists.
- [Element attributes](references/element-attributes.md) and [running code](references/running-code.md) cover cases where standard commands need help.
- [Request mocking](references/request-mocking.md) and [storage state](references/storage-state.md) cover specialized test setup.
- [Tracing](references/tracing.md), [video recording](references/video-recording.md), and [PR attachments](references/pr-attachments.md) cover capture and sharing.
