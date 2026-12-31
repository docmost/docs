---
sidebar_position: 14
tags:
    - business
    - enterprise
---

# MCP

Docmost provides a [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server that allows AI assistants and tools to interact with your workspace content. Through MCP, AI clients can search, read, create, and update pages, manage spaces, and more.

Most clients connect with OAuth: you sign in to Docmost, choose what the app may do, and no credentials are copied around. An API key remains available for clients that do not support OAuth, unless your admin has turned that off.

:::note
A valid Business or Enterprise license is required to unlock this feature.
:::

## Enabling MCP (Admin)

MCP must be enabled by a workspace admin before it can be used.

1. Go to **Settings** > **AI settings**.
2. Click the **MCP** tab.
3. Toggle the MCP switch on.
4. The **MCP Server URL** is displayed. It follows the format: `https://YOUR_DOCMOST_URL.com/mcp`.

Once enabled, any workspace member can connect their AI tools to the MCP server.

## Choosing MCP tools (Admin)

Workspace admins can enable or disable tools for the entire workspace. Changes apply to all new and existing MCP connections.

1. Go to **Settings** > **AI settings** > **MCP** and make sure MCP is on.
2. Under **Tools**, expand a group to check or uncheck individual tools. You can also select or clear a whole group using its checkbox, or use **All tools** for the entire list.
3. Click **Save**, then **Confirm**.

Once you save a custom selection, tools added in future releases stay disabled until a workspace admin enables them.

## Connecting with OAuth

Give your client the MCP server URL and it will handle the rest: it registers itself, sends you to Docmost to sign in, and asks you to authorize it.

On the authorization screen you choose what the application may do:

| Permission | Meaning |
|------|-------------|
| **Read** | View content without making changes |
| **Write** | Create and modify content |

The permissions the app requests are selected by default. Clear **Write** to limit the app to the read tools enabled in your workspace.

An application can never do more than your own account can. It acts as you, so space and page permissions still apply.

### claude.ai

1. Go to **Settings** > **Connectors** > **Add custom connector**.
2. Enter your MCP server URL: `https://YOUR_DOCMOST_URL.com/mcp`.
3. Click **Connect** and authorize the connector in the Docmost window that opens.

### ChatGPT

Custom MCP plugins require a paid ChatGPT plan and work on the web only.

1. Go to **Settings** > **Security and login** and turn on **Developer mode**.
2. Open [chatgpt.com/plugins](https://chatgpt.com/plugins) and click the **+** button.
3. Enter a name and description, set the connection to your MCP server URL: `https://YOUR_DOCMOST_URL.com/mcp`, and set authentication to **OAuth**.
4. Click **Create**. Docmost opens in a new window for you to sign in and authorize the connection.

### Claude Code

```bash
claude mcp add Docmost --transport http https://YOUR_DOCMOST_URL.com/mcp
```

Run `/mcp` inside Claude Code to start the login flow, then authorize Docmost in your browser.

### Cursor, VS Code, and other clients

Add the MCP server URL to the client's MCP configuration. Any client that supports remote MCP servers with OAuth will prompt you to sign in on first use.

```json
{
  "mcpServers": {
    "docmost": {
      "url": "https://YOUR_DOCMOST_URL.com/mcp"
    }
  }
}
```

## Managing authorized applications

Applications you authorize appear under **Settings** > **API keys** > **Authorized apps**, showing the permissions granted, when you authorized the app, and when it was last used.

Click the delete icon to revoke access. The application loses access immediately and must be authorized again to reconnect.

You stay connected as long as the application keeps using its access. Access tokens are short lived and renewed automatically; an application that goes unused for 30 days must be authorized again. Resetting your password also revokes every application you have authorized.

## Requiring OAuth (Admin)

Admins can require every MCP client to connect through OAuth. On self-hosted instances, enforcing OAuth requires the Enterprise edition.

1. Go to **Settings** > **AI settings** > **MCP**.
2. Turn on **Enforce OAuth**.

With this on, API keys are rejected by the MCP server. Clients that support OAuth are sent through the sign-in flow instead; clients configured with an API key stop working until they are reconnected.

## Connecting with an API key

For clients that do not support OAuth, you can authenticate with a personal API key. This option is unavailable when **Enforce OAuth** is on.

1. Go to **Settings** > **API keys**.
2. Click **Create API Key** and enter a name.
3. Under **Permissions**, choose **Read-only** to limit the client to read tools or **Read and write** to also allow changes.
4. Choose when the key expires and click **Create**.
5. Copy the key and store it securely. It cannot be viewed again.

The client sends the key as a Bearer token in the Authorization header.

### Claude Desktop

Add the following to your Claude Desktop configuration file (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "docmost": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://YOUR_DOCMOST_URL.com/mcp",
        "--header",
        "Authorization: Bearer YOUR_API_KEY"
      ]
    }
  }
}
```

Replace `https://YOUR_DOCMOST_URL.com` with your Docmost instance URL and `YOUR_API_KEY` with your API key.

### Claude Code

```bash
claude mcp add Docmost --transport http https://YOUR_DOCMOST_URL.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

Or using `mcp-remote`:

```bash
claude mcp add docmost -- npx -y mcp-remote https://YOUR_DOCMOST_URL.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor

Add the following to your Cursor MCP configuration (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "docmost": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://YOUR_DOCMOST_URL.com/mcp",
        "--header",
        "Authorization: Bearer YOUR_API_KEY"
      ]
    }
  }
}
```

## Supported Tools

Your client can see and use a tool only if it is [enabled for your workspace](#choosing-mcp-tools-admin) and your OAuth app or API key has the required permission.

### Pages

| Tool | Description |
|------|-------------|
| **search_pages** | Search for pages by keyword, optionally only those with certain labels |
| **get_page** | Get the content and labels of a specific page |
| **create_page** | Create a new page in a space, optionally from a template |
| **update_page** | Update an existing page's title or content |
| **list_pages** | List recent pages in a space or with a specific label |
| **list_child_pages** | List child pages of a specific page |
| **duplicate_page** | Duplicate a page within its space |
| **copy_page_to_space** | Copy a page to a different space |
| **move_page** | Move a page to a different position or parent |
| **move_page_to_space** | Move a page to a different space |

### Spaces

| Tool | Description |
|------|-------------|
| **get_space** | Get details of a specific space |
| **list_spaces** | List all spaces you have access to |
| **create_space** | Create a new space |
| **update_space** | Update a space's name or description |

### Comments

| Tool | Description |
|------|-------------|
| **get_comments** | Get comments on a page |
| **create_comment** | Add a comment to a page |
| **update_comment** | Update an existing comment |

### Labels

| Tool | Description |
|------|-------------|
| **list_labels** | List the labels used in your spaces |
| **add_page_labels** | Add labels to a page |
| **remove_page_labels** | Remove labels from a page |

Adding and removing [labels](/user-guide/pages/labels) needs edit access to the page. A label that doesn't exist yet is created when it is added.

### Templates

| Tool | Description |
|------|-------------|
| **list_templates** | List the templates you can use |
| **get_template** | Get the content of a template |

### Bases

| Tool | Description |
|------|-------------|
| **list_bases** | Find bases by name across your spaces or in one space |
| **get_base** | Get a base's properties and views |
| **list_base_rows** | List a base's rows, with filters and sorting |
| **get_base_row** | Get one row of a base |
| **create_base** | Create a base in a space or under a page |
| **create_base_property** | Add a property to a base |
| **update_base_property** | Rename a property or change its choices and options |
| **create_base_rows** | Add rows to a base |
| **update_base_rows** | Change cells in a base's rows |
| **create_base_view** | Add a table, kanban, calendar or timeline view |
| **update_base_view** | Change a view's filter, sorting or layout |

The base tools work with [Bases](/user-guide/bases). Tools can't delete bases, properties, rows or views. A property's type can only change while no row has a value in it. Page tools don't change a base's rows, and bases can't be duplicated or copied to another space through MCP yet.

### Other

| Tool | Description |
|------|-------------|
| **search_attachments** | Search for file attachments across the workspace |
| **list_workspace_members** | List members of the workspace |
| **get_current_user** | Get details of the authenticated user |

## Permissions

Your space and page permissions still apply. A client with write access cannot edit a page you can only view.

Disabling a tool affects only MCP. For example, if an admin disables **create_comment**, clients can no longer post comments on your behalf. You can still comment directly in Docmost wherever you have permission.
