---
sidebar_position: 8
tags:
  - enterprise
---

# Box

Browse and search Box, embed files, and display folders as lists or galleries in Docmost pages. This integration requires Docmost Enterprise. Each reader connects their own Box account and sees only content they can access in Box.

## Set up

To register the app, use a Box enterprise account with Developer Console access. For testing, we recommend signing up for a dedicated [Box Developer account](https://account.box.com/signup/developer).

:::tip Developer account signup for testing

A regular Box Individual account is not the same as a Developer account. Use the developer signup link above. If you already have a Box account, open the link in a private/incognito window and use an email address that is not already registered with Box. See [Box's account guidance](https://community.box.com/sdks-and-tools-7/box-developers-page-can-t-save-any-configuration-35195?postid=86873).

The developer account is for registering your test OAuth app. Each Docmost member still connects their own Box account.

:::

### Register the app

1. Open the [Box Developer Console](https://app.box.com/developers/console). Choose **New App**, select **User** for OAuth 2.0, and create the app. See [Box's OAuth setup guide](https://developer.box.com/guides/authentication/oauth2/oauth2-setup).
2. On **Configuration**, add this **OAuth 2.0 Redirect URI**:

   ```text
   https://docmost.example.com/api/integrations/oauth/box/callback
   ```

   Replace `https://docmost.example.com` with your Docmost URL (`APP_URL`).

3. Under **Application Scopes**, select only **Read all files and folders stored in Box** (`root_readonly`) and save. This is the [read-only scope](https://developer.box.com/guides/api-calls/permissions-and-errors/scopes#read-all-files-and-folders) Docmost requests.
4. Copy the app's **Client ID** and **Client Secret** from **Configuration**.

### Configure Docmost

```shell
INTEGRATION_BOX_CLIENT_ID=<client-id>
INTEGRATION_BOX_CLIENT_SECRET=<client-secret>
```

Set `APP_URL` to your Docmost base address without a path and restart Docmost. The registered redirect URI must match the callback URL generated from `APP_URL`.

Then [install Box in your workspace](/self-hosting/integrations#install-and-connect).

## Connect your account

Open **Settings** > **Account** > **Connections**, choose **Connect** beside **Box**, and sign in. You can also connect from a Box block on a page. Each member uses their own account; installing the integration connects the administrator's account only for that administrator.

## Add files and folders to a page

Type `/box` to open the picker. Browse folders or use the search field to find files and folders. Use the checkboxes to select items, choose **Embed** or **Mention**, and select **Insert**.

Embedded files display a preview. Multiple files share a block with arrows to move between them. Choose **Expand preview** for a larger view, or **Open in Box** to open the file in Box. Preview availability depends on the file and your Box permissions.

Box Notes (`.boxnote`) and Box Canvas (`.boxcanvas`) do not have an in-page preview in this integration. They show **Preview not available** with an **Open in Box** button.

Embedded folders start in **List view**. Choose **Gallery view** to show tiles with thumbnails where available. Open subfolders to browse their contents, use the folder path to go back, and search within the current folder. Select a file to preview it and use **Load more** when more results are available.

You can also paste a [supported link](#supported-links) into a paragraph and choose **Card**, **Mention**, or **Embed** in **Paste as**. While editing an embed, use **Block options** to convert it to a mention or remove it. Resize a file preview by dragging its edge or corner.

Manage files, folders, and sharing in Box. The integration provides read-only access from Docmost.

## What readers see

Sharing a Docmost page does not grant access to its Box content. Folder listings, search results, thumbnails, and file previews use the reader's own connected account.

| Reader | Display |
|--------|---------|
| Connected, with access | Files and folders available to that reader |
| Not connected | A prompt to connect their Box account |
| Connected, without access | An access-denied message |
| Viewing a public shared page | Generic links, without private previews or folder contents |

HTML, Markdown, and Word exports contain links to Box rather than copies of the external files. For cards and mentions, see the [integration guide](/self-hosting/integrations#cards-and-mentions).

## Supported links

| Link | Example |
|------|---------|
| File | `https://app.box.com/file/123456789` |
| Box Note | `https://app.box.com/notes/123456789` |
| Folder | `https://app.box.com/folder/123456789` |
| Shared file or folder | `https://app.box.com/s/abc123` |

Box organization subdomains are also supported. A shared link does not replace the reader's Box connection or grant their account access through Docmost.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Box shows **Some changes on the Configuration Page could not be saved** or returns **Unexpected error** | Check the account requirements under [Set up](#set-up). A regular Individual account may lack developer access. If saving still fails, contact Box Support with the app ID and failed request details. |
| Box is missing from **Connections** | A workspace administrator must [install Box](/self-hosting/integrations#install-and-connect). Check that the workspace has an Enterprise license. |
| Installation reports a missing environment variable | Set both Box credentials and restart Docmost. Use the app's client ID and secret. |
| OAuth fails or the redirect URI is rejected | Check the app type, credentials, `root_readonly` scope, and callback URL against `APP_URL`. |
| **Connection expired** | Choose **Reconnect** under **Connections**. Reconnect after changing the app's permissions as well. |
| You do not have access to an item | Open it in Box with your connected account. Ask the owner to grant that account access, then reload the Docmost page. |
| An item was moved or deleted | Check its location in Box and select it again from the picker if needed. |
| **Preview not available** | Choose **Open in Box** to view the file there. |
| Folder results have expired | Choose **Refresh** in the folder block and search or browse again. |

For connection and uninstall steps, see [Integrations](/self-hosting/integrations).
