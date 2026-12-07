# Browser sessions

## Contents

- Signed-in Chrome or Edge
- Repeated approval prompts
- Cleanup
- Fresh browser sessions

## Signed-in Chrome or Edge

Prefer the launcher the workspace documents. Read `docs/agents/playwright-cli.md`, then a Playwright CLI section in `AGENTS.md` or `CLAUDE.md`. Run that command from the working directory you will use for the rest of the task. The documented launcher is the place for this machine's browser path, profile directory name, and vault item. Do not copy those into the skill or the reply.

When no workspace file documents a launcher, run [the bundled helper](../scripts/attach.py) from that same directory. Resolve the script from this skill folder:

```bash
python3 -B "<skill-dir>/scripts/attach.py" --browser edge --profile "Profile 2" --task opencode-calendar
```

`--task` names the harness and the thread (`claude-…`, `codex-…`, or `opencode-…`). The helper appends a random suffix and prints `Playwright session:` plus `Working directory:`. Reuse both on every later command. One attachment per Claude, Codex, or OpenCode thread. A later command in that thread uses the printed name. Attaching again creates a different session and leaves the old group in the browser.

`--profile` is the last component of the browser's profile path, such as `Default` or `Profile 2`. Tabs in that profile share its sign-in. Chrome and Edge keep separate profiles and separate tokens. Omit `--profile` to let the extension pick the profile it is installed in.

The helper asks for connection approval by default. It drops `PLAYWRIGHT_MCP_EXTENSION_TOKEN` from the environment unless you pass `--use-profile-token` with an explicit `--profile`, so a Chrome token already in the environment is not sent to Edge. For a trusted unattended run, the workspace launcher should supply the token that belongs to that profile. The helper redacts the token from attach errors and never prints it.

`Playwright Extension not found` also means the profile directory could not be read. A permission error is reported the same way as a missing install. A custom browser executable or profile path belongs in the workspace launcher.

After attachment, open the work page with `tab-new <app-url>`. The first tab is the extension connection page and may be blank. Confirm the work page by reading its title, a heading, or an account identifier. Quote that text.

`playwright-cli list` shows sessions for the workspace resolved from the current directory. The CLI walks up at most 10 levels looking for `.playwright`. Two directories that find different markers, or only one of which finds one, do not share a session store. With no marker, they share the default store, so a session can still appear in `list` from another directory. A missing session then means the thread attached under another name, or the command resolved a different workspace. Snapshot files still follow the current directory: they land in that directory's `.playwright-cli`.

For a browser exposed through a Playwright server or a debugging endpoint, see `playwright-cli --help attach`. Use the extension launcher for concurrent threads on a shared signed-in profile.

## Repeated approval prompts

A dialog on every attach means the token is missing, has whitespace the extension does not have, or belongs to a different browser profile. Compare fingerprints. Do not print, echo, snapshot, or quote the token. If a snapshot file contains it, do not read that line into the transcript.

Configured token, length and hash only:

```bash
python3 - <<'PY'
import hashlib, os
token = os.environ.get("PLAYWRIGHT_MCP_EXTENSION_TOKEN", "")
if not token:
    print("extension token: unset")
else:
    digest = hashlib.sha256(token.encode()).hexdigest()[:12]
    print(f"extension token: set len={len(token)} sha256={digest}")
PY
```

On that profile's extension page, hash the displayed token in the page and return the same two fields:

```bash
playwright-cli "-s=$session" run-code "async page => {
  const text = await page.locator('body').innerText();
  const match = text.match(/PLAYWRIGHT_MCP_EXTENSION_TOKEN\\s*[:=]\\s*(\\S+)/);
  if (!match) return 'token-not-shown';
  const token = match[1];
  const digest = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(token));
  const hex = [...new Uint8Array(digest)].map(b => b.toString(16).padStart(2, '0')).join('').slice(0, 12);
  return 'len=' + token.length + ' sha256=' + hex;
}"
```

Read the result as follows:

- Unset: every attach asks for approval. That is expected until the user approves, or until the workspace launcher supplies the matching token.
- Length or hash differs: the stored secret is stale, has a trailing newline, or was copied from another profile. Update it in the workspace launcher or the vault. Do not paste the new token into chat.
- Same fingerprint, and the dialog still appears: an approval dialog is already waiting in that profile, or the launcher targeted a different profile directory than the page you hashed. Approve with no existing tabs selected, or dismiss the stale dialog.
- The helper was run without `--use-profile-token`: it ignored whatever token the parent environment had. A prompt then means interactive approval, not a leaked mismatch.

Retry without the token only when the user is there to approve. Do not retry in a loop.

## Cleanup

`detach --close-tabs` belongs to Playwright CLI 0.1.25 and later. Check `playwright-cli --help detach` before relying on it.

For a group this task owns, run this on success and after an error:

```bash
playwright-cli "-s=$session" detach --close-tabs
```

Plain `detach` only drops the CLI connection. The initial blank tab and the tab group stay in the browser. `--close-tabs` closes the tabs that belong to that session, including the blank connection tab, so Chrome or Edge removes the group. It does not close tabs outside the session.

When the user wants a result left open, or the session is attached to a tab they already had, `tab-close` only the other tabs this task created, then plain `detach`. `--close-tabs` would close the kept tab and any pre-existing tab in the group.

End a fresh `open` session with `close`, not `detach`. Leave a signed-in profile signed in: do not `close`, `close-all`, `kill-all`, or clear cookies to finish an extension session.

## Fresh browser sessions

A fresh session has its own tabs and its own browser storage. `open` keeps that profile in memory by default. For a test that must persist across restarts, use `open --persistent` under a unique session name, or `open --profile` with a dedicated test directory. An active persistent profile is locked to its running browser process.

Use the same `-s` and the same working directory from startup through `close`.

```bash
session="chrome-check-layout-$(uuidgen | tr -d '-' | cut -c1-12)"
playwright-cli "-s=$session" open --browser=chrome
playwright-cli "-s=$session" close
```

Use `--browser=msedge` for an independent Edge browser. This does not attach to the user's signed-in profile.
