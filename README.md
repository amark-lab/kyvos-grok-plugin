# kyvos-grok-plugins

A Grok Build plugin marketplace for Kyvos. It works in both the Grok Build
desktop app (ex-Cursor) and the Grok Build terminal app (TUI).

| File                               | Read by          |
|------------------------------------|------------------|
| `.cursor-plugin/marketplace.json`  | Desktop app      |
| `.grok-plugin/marketplace.json`    | TUI              |

## Plugins

| Plugin          | Folder                    | What it does                                                        |
|-----------------|---------------------------|---------------------------------------------------------------------|
| `kyvos-connect` | `plugins/kyvos-connect/`  | Connects to a Kyvos MCP server (`kyvos-mcp-server`), scoped to one folder, AI space and toolkit |

## Getting started

Don't download this repository as a ZIP. Grok Build reads a marketplace with
git, and a ZIP has no `.git` folder, so loading it fails (see
[Troubleshooting](#troubleshooting)). Use one of these instead.

### 1. Add the marketplace from GitHub (recommended)

In Grok Build, add this URL as a plugin marketplace:

```text
https://github.com/amark-lab/kyvos-grok-plugin
```

Then install `kyvos-connect` from it and fill in **Configure**
(see [Configure](#configure)). You get updates when the repository changes.

### 2. Clone it and add the local folder

If you want a local copy, clone it with git:

```bash
git clone https://github.com/amark-lab/kyvos-grok-plugin.git
```

Then add the cloned folder as a plugin marketplace in Grok Build. Run
`git pull` in it to get updates.

### 3. Install only the plugin, without a marketplace

- **Desktop:** copy `plugins/kyvos-connect/` to `~/.cursor/plugins/local/kyvos-connect/` and restart Grok Build.
- **TUI:** install the plugin from `plugins/kyvos-connect/` with Grok Build's plugin command.

This needs no git, so a ZIP download works here, but you won't get updates
automatically.

## Troubleshooting

**"Failed to resolve git ref "HEAD" … does not appear to be a git repository"**

The marketplace was added from a folder that isn't a git repository, usually
a ZIP download. To fix it:

1. In Grok Build, uninstall `kyvos-connect` and remove that marketplace.
2. Add the marketplace again using option 1 or 2 above.
3. Install `kyvos-connect` and fill in **Configure** again.

## kyvos-connect

The plugin ships no URL or names of its own. Each user sets four values:

| Variable             | What it is                               | Example                       |
|----------------------|------------------------------------------|-------------------------------|
| `KYVOS_BASE_URL`     | Kyvos MCP endpoint, with no `?` query    | `https://mcp.example.com/mcp` |
| `KYVOS_FOLDER_NAME`  | Kyvos folder holding the semantic models | `your-folder-name`            |
| `KYVOS_SPACE_NAME`   | Kyvos AI space to use                    | `your-aispace-name`           |
| `KYVOS_TOOLKIT`      | `building_blocks` or `insights`          | `building_blocks` (default)   |

The folder and AI space names are sent to the server as the
`Kyvos-Folder-Name` and `Kyvos-Entity-Name` request headers. The toolkit is
added to the URL as `?toolkit=<value>`.

### Configure

Pick one route, in this order of preference.

#### 1. Desktop: Configure screen

Open **Plugins → kyvos-connect → Configure**, fill in **Kyvos MCP URL**,
**Kyvos folder name** and **Kyvos AI space name**, and pick a **Kyvos toolkit**.

#### 2. Desktop: environment variables

The plugin's own server reads its values only from the Configure screen, not
from environment variables. To use environment variables instead, run the
server from your own `~/.cursor/mcp.json`, which reads them with `${env:NAME}`.

1. Set the four variables.
   - **Windows:** Start → "Edit environment variables for your account" → New, once per variable.
   - **Mac or Linux:** add to `~/.zshrc` or `~/.bashrc`:

     ```bash
     export KYVOS_BASE_URL="https://mcp.example.com/mcp"
     export KYVOS_FOLDER_NAME="your-folder-name"
     export KYVOS_SPACE_NAME="your-aispace-name"
     export KYVOS_TOOLKIT="building_blocks"   # or insights
     ```

   - **Mac, if the Dock-launched app doesn't pick them up:** run
     `launchctl setenv KYVOS_BASE_URL "..."` (and the same for the other three),
     or start the app from a terminal.

2. Add this block to `~/.cursor/mcp.json`:

   ```json
   {
     "mcpServers": {
       "kyvos-mcp-server": {
         "url": "${env:KYVOS_BASE_URL}?toolkit=${env:KYVOS_TOOLKIT}",
         "headers": {
           "Kyvos-Folder-Name": "${env:KYVOS_FOLDER_NAME}",
           "Kyvos-Entity-Name": "${env:KYVOS_SPACE_NAME}"
         }
       }
     }
   }
   ```

3. Turn off the plugin's copy of `kyvos-mcp-server` so two don't run, then fully
   quit and reopen Grok Build.

#### 3. TUI: your own config

Add the server to `~/.grok/config.toml`:

```toml
[mcp_servers.kyvos-mcp-server]
url = "${KYVOS_BASE_URL}?toolkit=${KYVOS_TOOLKIT}"

[mcp_servers.kyvos-mcp-server.headers]
Kyvos-Folder-Name = "${KYVOS_FOLDER_NAME}"
Kyvos-Entity-Name = "${KYVOS_SPACE_NAME}"
```

#### 4. Fallback: your own mcp.json

Copy this block into `~/.cursor/mcp.json` with your real values, then disable
the plugin's copy of the server so two don't run:

```json
{
  "mcpServers": {
    "kyvos-mcp-server": {
      "url": "https://mcp.example.com/mcp?toolkit=building_blocks",
      "headers": {
        "Kyvos-Folder-Name": "your-folder-name",
        "Kyvos-Entity-Name": "your-aispace-name"
      }
    }
  }
}
```

Never edit the plugin's cached files: plugin updates overwrite them.

### Check it works

- **Desktop:** the server shows as connected in **Settings → MCP**.
- **TUI:** `grok mcp list` shows `kyvos-mcp-server`, and `grok mcp doctor` reports it healthy.
