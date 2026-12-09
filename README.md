# Kyvos Plugins

A Grok Build plugin marketplace for Kyvos, for the Grok Build desktop app
(ex-Cursor). The marketplace is defined in `.cursor-plugin/marketplace.json`.

## Plugins

| Plugin          | Folder                    | What it does                                                        |
|-----------------|---------------------------|---------------------------------------------------------------------|
| `kyvos` (Kyvos) | `plugins/kyvos/` | Connects to a Kyvos MCP server (`kyvos`), scoped to one folder, AI space and toolkit, and adds two analysis skills |

## Getting started

Don't download this repository as a ZIP. Grok Build reads a marketplace with
git, and a ZIP has no `.git` folder, so loading it fails (see
[Troubleshooting](#troubleshooting)). Use one of these instead.

### 1. Add the marketplace from GitHub (recommended)

In Grok Build, add this URL as a plugin marketplace:

```text
https://github.com/amark-lab/kyvos-grok-plugin
```

Then install `kyvos` from it and fill in **Configure**
(see [Configure](#configure)). You get updates when the repository changes.

### 2. Clone it and add the local folder

If you want a local copy, clone it with git:

```bash
git clone https://github.com/amark-lab/kyvos-grok-plugin.git
```

Then add the cloned folder as a plugin marketplace in Grok Build. Run
`git pull` in it to get updates.

### 3. Install only the plugin, without a marketplace

Copy `plugins/kyvos/` to `~/.cursor/plugins/local/kyvos/` and
restart Grok Build. This needs no git, so a ZIP download works here, but you won't get updates
automatically.

## Troubleshooting

**"Failed to resolve git ref "HEAD" … does not appear to be a git repository"**

The marketplace was added from a folder that isn't a git repository, usually
a ZIP download. To fix it:

1. In Grok Build, uninstall `kyvos` and remove that marketplace.
2. Add the marketplace again using option 1 or 2 above.
3. Install `kyvos` and fill in **Configure** again.

## Kyvos plugin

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

#### 1. Configure screen

Open **Plugins → Kyvos → Configure**, fill in **Kyvos MCP URL**,
**Kyvos folder name** and **Kyvos AI space name**, and pick a **Kyvos toolkit**.

#### 2. Environment variables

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
       "kyvos": {
         "url": "${env:KYVOS_BASE_URL}?toolkit=${env:KYVOS_TOOLKIT}",
         "headers": {
           "Kyvos-Folder-Name": "${env:KYVOS_FOLDER_NAME}",
           "Kyvos-Entity-Name": "${env:KYVOS_SPACE_NAME}"
         }
       }
     }
   }
   ```

3. Turn off the plugin's copy of `kyvos` so two don't run, then fully
   quit and reopen Grok Build.

#### 3. Fallback: your own mcp.json

Copy this block into `~/.cursor/mcp.json` with your real values, then disable
the plugin's copy of the server so two don't run:

```json
{
  "mcpServers": {
    "kyvos": {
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

The server shows as connected in **Settings → MCP**. If it says it needs
login, click it and sign in to Kyvos in the browser page that opens.

### Skills

The plugin adds two skills on top of the MCP server. Type the skill name, then
your question:

| Skill | Example | What it does |
|---|---|---|
| `explain-change` | `/explain-change why did refunds rise in November?` | Explains why a metric moved: confirms the change is real, then loops (pull data, show it, decide whether to go deeper) until the drivers are specific enough to act on or a clear stop rule is met |
| `discover` | `/discover what am I missing in waste?` | Learns which factors matter for an area, then tests them for insights nobody asked about, and keeps the two or three that meet a concrete rule and survive a check |

Both skills adapt to the toolkit you configured:

- **`insights`:** they ask `kyvos_get_insights` one question at a time, read
  each answer, and choose the next question from it.
- **`building_blocks`:** they orchestrate the separate tools themselves. When
  the AI space enables the business context graph, the graph decides what to
  query; otherwise the semantic model and the AI space's business context do.
  Search Docs is used when a document's purpose fits, for example thresholds
  and playbooks.
