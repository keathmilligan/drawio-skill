# drawio-skill

AI agent skills for generating draw.io (diagrams.net) XML diagrams and publishing them to Confluence. Works with both [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and [OpenCode](https://opencode.ai).

## What This Does

Two skills that work together:

1. **`drawio`** -- Generates draw.io XML diagrams directly (no MCP server required). Covers four diagram types used in software architecture documentation:
   - Block diagrams (system architecture, deployment topology)
   - Sequence diagrams (API call flows, protocol interactions)
   - Message flow diagrams (event-driven architectures, pub/sub)
   - Flowcharts (decision logic, process workflows)

2. **`drawio-confluence`** -- Downloads, uploads, and updates draw.io diagrams on Confluence using the [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) MCP server (see [Why not the official Atlassian MCP server?](#why-not-the-official-atlassian-mcp-server) below).

## Why Direct XML Generation?

The diagram skill generates draw.io XML directly rather than using an MCP server. This is deliberate:

- **Single file write** -- No multi-step MCP tool call sequences
- **No runtime dependencies** -- Works anywhere the agent can write files
- **Patchable output** -- XML is indented (one `mxCell` per line) so agents can edit existing diagrams
- **Good enough for architecture diagrams** -- The four supported diagram types cover the most common software architecture documentation needs

## Project Structure

```
drawio-skill/
  drawio/
    SKILL.md                       # Main diagram generation skill
    references/
      best-practices.md            # Edge routing, anti-patterns, quality checklist
    templates/
      block-diagram.drawio.xml     # Block diagram starter template
      sequence-diagram.drawio.xml
      message-flow.drawio.xml
      flowchart.drawio.xml
  drawio-confluence/
    SKILL.md                       # Confluence diagram management skill
```

## Installation

### Claude Code

Copy the skill directories into your project's `.claude/skills/`:

```bash
cp -r drawio-skill/drawio your-project/.claude/skills/
cp -r drawio-skill/drawio-confluence your-project/.claude/skills/
```

### OpenCode

Copy the skill directories into your project's `.opencode/skills/`:

```bash
cp -r drawio-skill/drawio your-project/.opencode/skills/
cp -r drawio-skill/drawio-confluence your-project/.opencode/skills/
```

### Atlassian MCP Server (Required for Confluence)

The `drawio-confluence` skill requires the `sooperset/mcp-atlassian` MCP server with the `confluence_attachments` toolset enabled.

#### Why not the official Atlassian MCP server?

The [official Atlassian Rovo MCP server](https://www.atlassian.com/platform/remote-mcp-server) (`mcp.atlassian.com`) supports page-level Confluence operations (create, read, update, search) but **does not support attachment operations** (upload, download, list, delete). Since managing `.drawio` diagrams on Confluence requires uploading and downloading file attachments, this skill uses the `sooperset/mcp-atlassian` server which provides a complete `confluence_attachments` toolset.

If you already use the official Atlassian MCP server for other Jira/Confluence work, you can run both servers side by side -- just give them different names in your MCP config.

#### Configuration

Configure `sooperset/mcp-atlassian` in your agent's MCP settings:

**Claude Code** (`.claude/settings.json`):

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "CONFLUENCE_URL": "https://your-instance.atlassian.net/wiki",
        "CONFLUENCE_USERNAME": "you@example.com",
        "CONFLUENCE_API_TOKEN": "<your-api-token>",
        "TOOLSETS": "default,confluence_attachments"
      }
    }
  }
}
```

**OpenCode** (`.opencode/config.json`):

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "CONFLUENCE_URL": "https://your-instance.atlassian.net/wiki",
        "CONFLUENCE_USERNAME": "you@example.com",
        "CONFLUENCE_API_TOKEN": "<your-api-token>",
        "TOOLSETS": "default,confluence_attachments"
      }
    }
  }
}
```

Note: `TOOLSETS=default,confluence_attachments` is required to enable the attachment tools (`confluence_upload_attachment`, `confluence_download_attachment`, etc.), which are not in the default toolset.

If you also use the official Atlassian MCP server, configure it separately under a different name (e.g., `atlassian-official`):

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "CONFLUENCE_URL": "https://your-instance.atlassian.net/wiki",
        "CONFLUENCE_USERNAME": "you@example.com",
        "CONFLUENCE_API_TOKEN": "<your-api-token>",
        "TOOLSETS": "default,confluence_attachments"
      }
    },
    "atlassian-official": {
      "type": "remote",
      "url": "https://mcp.atlassian.com/v1/sse",
      "oauth": {}
    }
  }
}
```

## Usage

### Generate a Diagram

Ask your agent to create a diagram:

> Create a block diagram showing our microservices architecture with an API gateway, three services (users, orders, notifications), a PostgreSQL database, Redis cache, and RabbitMQ message queue.

> Create a sequence diagram showing the OAuth 2.0 authorization code flow between the browser, auth server, and resource server.

> Create a message flow diagram for our order processing pipeline showing Kafka topics, consumer groups, and the dead letter queue.

> Create a flowchart for the CI/CD pipeline showing build, test, security scan, staging deploy, approval gate, and production deploy steps.

The agent writes a `.drawio` or `.drawio.xml` file that can be opened in [draw.io desktop](https://github.com/jgraph/drawio-desktop/releases) or [app.diagrams.net](https://app.diagrams.net).

### Publish to Confluence

> Publish the system architecture diagram to the DEV space in Confluence under the "Architecture" page.

The agent will search for existing pages, create or update the target page, upload the `.drawio` file as an attachment, and link it in the page content.

## Templates

The `templates/` directory contains complete working examples for each diagram type. The agent uses these as starting points and adapts them to the specific request. Each template demonstrates:

- Proper XML structure with required root cells
- Consistent color palette and styling
- Explicit edge connection points for deterministic rendering
- Grid-aligned coordinates (10px grid)
- HTML labels with proper entity encoding

## Credits

The skill content was synthesized from research into several open-source draw.io agent skill implementations:

- [alycd/agent-skills](https://github.com/alycd/agent-skills)
- [i9wa4/dotfiles](https://github.com/i9wa4/dotfiles)
- [rockyco/claude-drawio-plugin](https://github.com/rockyco/claude-drawio-plugin)
- [thomast1906/github-copilot-agent-skills](https://github.com/thomast1906/github-copilot-agent-skills)
- [timblaktu/nixcfg](https://github.com/timblaktu/nixcfg)
