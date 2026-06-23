# Finder Quick Actions — Claude Code & VS Code

> Right-click any folder in Finder and open it straight in Claude Code or VS Code. **macOS only.**

Two macOS Quick Actions (Finder services) that open a folder from the right-click
menu in **Claude Code** (desktop app) or **VS Code**.

| Quick Action | What it does | Under the hood |
|---|---|---|
| **Open Claude Code Here** | Starts a new Claude Code session in the Claude desktop app with the selected folder as the working directory | `open "claude://code/new?folder=<path>"` |
| **Open in VS Code** | Opens the selected folder in VS Code | `open -b com.microsoft.VSCode "<path>"` |

## Installation

1. Double-click `Open Claude Code Here.workflow` → click **Install**.
2. Double-click `Open in VS Code.workflow` → click **Install**.

   (Alternatively, manually: copy both `.workflow` folders into `~/Library/Services/`.)

3. Right-click a folder in Finder → **Quick Actions** → pick the action.

If an action does not show up in the menu right away, enable it under
**System Settings → Keyboard → Keyboard Shortcuts → Services → Files and Folders**,
or log out and back in once so Finder reloads the services list.

## Requirements

- **macOS** (the actions are scoped to Finder and target folders).
- **Open Claude Code Here**: the **Claude desktop app** must be installed — it provides
  the `claude://` URL scheme. The first time you open a folder that isn't yet trusted,
  the app shows a trust confirmation; that is expected security behavior.
- **Open in VS Code**: **VS Code** installed under bundle id `com.microsoft.VSCode`
  (the standard download). We intentionally use `open -b` instead of the `code` CLI,
  so it works even if you haven't run "Shell Command: Install 'code' command in PATH".
  If VS Code isn't installed, the action does nothing (the underlying `open -b` fails
  silently).
- No other dependencies.

## Not signed

The workflows are not code-signed. On a Gatekeeper prompt you can just click
**Install** / **Open** (or right-click → Open). Fine for internal sharing.

## Customizing

The logic lives in each `.workflow`'s `Contents/document.wflow` (the `COMMAND_STRING`).
You can also open a workflow in **Automator** to, for example:

- pass a fixed starting prompt to Claude: `claude://code/new?folder=<path>&q=<prompt>`;
- open the folder in **Cowork** instead of Code: `claude://cowork/new?folder=<path>`;
- use a different editor (change the bundle id in `open -b`; find an app's id with
  `osascript -e 'id of app "AppName"'`).

## Background — the Claude deep link

The Claude desktop app (`com.anthropic.claudefordesktop`) registers the `claude://`
URL scheme. The `claude://code/new` route accepts these query parameters:

- `folder=<absolute path>` — working directory for the new Code session (may be repeated);
- `file=<absolute path>` — add a file to the session;
- `q=` or `prompt=` — initial prompt.

The path must be URL-encoded (spaces → `%20`, etc.). The **Open Claude Code Here** action
does that encoding with a small `perl` one-liner (perl ships with macOS by default).

## Disclaimer

This is an independent, unofficial utility. It is not affiliated with, endorsed by,
or supported by Anthropic or Microsoft. "Claude", "Anthropic", "Visual Studio Code",
"VS Code", and "Microsoft" are trademarks of their respective owners. The `claude://`
deep link it relies on is undocumented and may change or stop working in a future
release of the Claude desktop app.

## License

[MIT](LICENSE) © 2026 Rutger Meekers
