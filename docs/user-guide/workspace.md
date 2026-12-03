---
sidebar_position: 3
---

# Workspace
In **Docmost**, a **workspace** serves as the primary container for organizing your documentation and collaboration efforts. It encompasses all your content, user roles, and permissions. Within a workspace, you can create multiple **spaces** to categorize and manage information related to different teams, projects, or departments.

### Workspace Structure

- **Workspace**: The top-level entity that houses all your documentation.
- **Spaces**: Subdivisions within a workspace, each dedicated to a specific team, project, or department.
- **Pages**: Individual documents residing within spaces.

> This hierarchical structure — `Workspace → Space → Page` — facilitates organized and efficient content management.

### User Roles and Permissions

Within a workspace, users can be assigned different roles:

- **Owner**: Has full administrative control over the workspace.
- **Admin**: Can manage spaces and users within the workspace.
- **Member**: Has access to assigned spaces and can contribute content based on permissions.

Each space within the workspace can define its own set of permissions:

- **Full Access**: Can manage the space, including adding or removing members and editing content.
- **Can Edit**: Can modify content within the space but cannot manage members.
- **Can View**: Read-only access to the space's content.

### View a Member's Access

Workspace owners and admins can see which spaces a member has access to and which groups they belong to. This is available in the Enterprise edition.

1. Go to **Settings** > **Members**.
2. Click the **...** menu next to the member.
3. Select **View access**.

The dialog has two tabs, each with a search box:

- **Spaces**: Every space the member can reach, with their role in it (**Full access**, **Can edit** or **Can view**). It shows whether they are in the space directly or through which groups. Archived spaces carry an **Archived** badge.
- **Groups**: The groups the member belongs to, with how many spaces each group grants and how many members it has.

Spaces are listed even if you are not a member of them yourself. Page-level restrictions are not shown. The dialog is read-only.

### Integrations

Workspace admins install and uninstall providers from **Settings** > **Integrations**. Each member connects their own account from **Settings** > **Account** > **Connections** to see link previews. See [Integrations](/self-hosting/integrations) for setup and supported providers.
