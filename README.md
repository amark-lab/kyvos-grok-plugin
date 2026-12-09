# Kyvos plugins for Grok Build

Connect Grok Build to Kyvos semantic layer's MCP server and skills for accurate,
high-performance agentic analysis.

## Before you connect

- A Kyvos deployment with the MCP server enabled
- A Kyvos folder and AI space you can access

## Install

1. Add the Kyvos plugin to Grok Build in one of these ways:
   - **Git repository:** choose **Import from Git repository** and enter
     `https://github.com/amark-lab/kyvos-grok-plugin`.
   - **Local copy:** clone the repository, then add the cloned folder as a
     plugin marketplace. Run `git pull` in that folder to get updates.

     ```bash
     git clone https://github.com/amark-lab/kyvos-grok-plugin.git
     ```

2. Install the **Kyvos** plugin, open **Configure** and fill in:

   | Field | Value |
   |---|---|
   | Kyvos MCP URL | `https://<your-kyvos-domain>/mcp` |
   | Kyvos folder name | Your Kyvos folder name |
   | Kyvos AI space name | Your Kyvos AI space name |
   | Kyvos toolkit | `building_blocks` or `insights` |

3. Sign in to Kyvos when prompted. The server shows as connected in
   **MCPs**.

If the **Configure** option isn't available, set `KYVOS_BASE_URL`,
`KYVOS_FOLDER_NAME`, `KYVOS_SPACE_NAME` and `KYVOS_TOOLKIT` as environment
variables, then quit and reopen Grok Build:

- **Mac:** run these in Terminal:

  ```bash
  launchctl setenv KYVOS_BASE_URL "https://<your-kyvos-domain>/mcp"
  launchctl setenv KYVOS_FOLDER_NAME "<your-kyvos-folder-name>"
  launchctl setenv KYVOS_SPACE_NAME "<your-kyvos-ai-space-name>"
  launchctl setenv KYVOS_TOOLKIT "building_blocks"
  ```

  These reset when the Mac restarts, so run them again after a restart.

- **Windows:** run these in PowerShell or Command Prompt:

  ```powershell
  setx KYVOS_BASE_URL "https://<your-kyvos-domain>/mcp"
  setx KYVOS_FOLDER_NAME "<your-kyvos-folder-name>"
  setx KYVOS_SPACE_NAME "<your-kyvos-ai-space-name>"
  setx KYVOS_TOOLKIT "building_blocks"
  ```

  Or use Start → **Edit environment variables for your account**.

## Skills

| Skill | Example | What it does |
|---|---|---|
| `explain-change` | `/explain-change why did refunds rise in November?` | Confirms the change is real, then finds the drivers behind it down to something you can act on |
| `discover` | `/discover what am I missing in waste?` | Surfaces two or three non-obvious insights in an area, each backed by data |

You can also ask questions in chat; the MCP server answers them directly.

## Toolkits

- **insights**: Kyvos answers each question end to end.
- **building_blocks**: the agent works with the semantic model, business context
  graph and documents directly, for more control over the analysis.

## Notes

- Queries run as the signed-in Kyvos user and respect their permissions.
- For reference, Kyvos can also be added outside the plugin as your own MCP
  server in `~/.cursor/mcp.json`:

  ```json
  {
    "mcpServers": {
      "kyvos": {
        "url": "https://<your-kyvos-domain>/mcp?toolkit=building_blocks",
        "headers": {
          "Kyvos-Folder-Name": "<your-kyvos-folder-name>",
          "Kyvos-Entity-Name": "<your-kyvos-ai-space-name>"
        }
      }
    }
  }
  ```

## Support

For issues or questions, contact support@kyvos.io.

## License

Apache-2.0
