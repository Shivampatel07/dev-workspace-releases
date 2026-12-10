<p align="center">
  <img src="assets/icon.png" width="96" alt="Dev Workspace icon">
</p>

<h1 align="center">Dev Workspace</h1>

<p align="center">
  An offline, local-first desktop app for developers: glossary, docs, snippets, workflows and an encrypted vault, organised by project, with one global search.
  <br>
  <strong>Nothing leaves your machine.</strong>
</p>

<p align="center">
  <a href="https://github.com/Shivampatel07/dev-workspace-releases/releases/latest"><strong>⬇ Download the latest release</strong></a>
</p>

![Glossary](screenshots/glossary-dark.png)

## What's inside

| | |
|---|---|
| **Glossary** | Terms, acronyms and their meanings, grouped by category and project. |
| **Docs** | Markdown docs in folders, with live preview, code highlighting, tables and links between docs. |
| **Snippets** | Code you reuse, with syntax highlighting and one-key copy. |
| **Workflows** | Step-by-step runbooks: copy each command, tick it off, or copy the whole thing as a script. |
| **Vault** | Passwords, API keys and `.env` sets, encrypted with a master password. |
| **Search** | `Ctrl K` finds anything across every project in milliseconds. |
| **AI connection** | Let an AI assistant (MCP) read and add to your workspace over a local-only connection. Changes appear in the app live. The vault is never reachable from it. |

## Screenshots

| Dashboard | Docs |
|---|---|
| ![Dashboard](screenshots/dashboard-dark.png) | ![Docs](screenshots/docs-dark.png) |
| **Snippets** | **Workflows** |
| ![Snippets](screenshots/snippets-light.png) | ![Workflows](screenshots/workflows-light.png) |
| **Vault** | **Glossary (light)** |
| ![Vault](screenshots/vault-dark.png) | ![Glossary](screenshots/glossary-light.png) |

Light and dark themes are both included.

## Install (Linux x64)

Download from the [latest release](https://github.com/Shivampatel07/dev-workspace-releases/releases/latest).

**AppImage** (any distribution)

```bash
chmod +x "Dev Workspace-<version>.AppImage"
./"Dev Workspace-<version>.AppImage"
```

**.deb** (Debian, Ubuntu and derivatives)

```bash
sudo apt install ./dev-workspace_<version>_amd64.deb
```

**Check your download** (put `SHA256SUMS.txt` in the same folder):

```bash
sha256sum -c --ignore-missing SHA256SUMS.txt
```

Windows and macOS builds are coming later.

## Good to know

- **Builds are not signed yet.** This is expected for a release candidate.
- **Your data stays local.** It lives in `~/.config/Dev Workspace/`. Installing a newer version keeps it and upgrades it. Uninstalling does not delete it.
- **No network access.** The app makes no network calls and has no auto-update: get new versions from [Releases](https://github.com/Shivampatel07/dev-workspace-releases/releases).
- **Backups:** Settings → Backup & data makes encrypted backups to a folder you choose.
- If the app does not start on a system that restricts unprivileged user namespaces, Electron's sandbox helper needs to be set up. See the release notes.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Shivampatel07/dev-workspace-releases/issues).

## License

Free to use. See [LICENSE](LICENSE).
