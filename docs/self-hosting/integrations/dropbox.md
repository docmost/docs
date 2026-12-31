---
sidebar_position: 9
tags:
  - enterprise
---

# Dropbox

Browse and search Dropbox, embed files, and display folders as lists or galleries in Docmost pages. This integration requires Docmost Enterprise. Each reader connects their own Dropbox account and sees only content available to that account.

## Set up

### Register the app

1. In the [Dropbox App Console](https://www.dropbox.com/developers/apps), create a **Scoped access** app with **Full Dropbox** access. [Full Dropbox](https://docs.dropboxapi.com/dropbox-api/docs/oauth#content-access) lets Docmost browse existing files and folders in each connected account.
2. Under **Settings** > **OAuth 2** > **Redirect URIs**, add:

   ```text
   https://docmost.example.com/api/integrations/oauth/dropbox/callback
   ```

   Replace `https://docmost.example.com` with your Docmost URL (`APP_URL`).

3. On **Permissions**, enable these scopes and save:

   | Scope | Purpose |
   |-------|---------|
   | `account_info.read` | Identify the connected account |
   | `files.metadata.read` | Browse folders, read file details, and search |
   | `files.content.read` | Display file previews and thumbnails |
   | `sharing.read` | Resolve shared links |

4. Copy **App key** and **App secret** from **Settings** > **Credentials**. For testing with other accounts, enable **Development users** > **Enable additional users**. See the [Dropbox console guide](https://docs.dropboxapi.com/dropbox-api/docs/get-started/tutorial/app-console).

For a wider rollout, follow Dropbox's [production approval process](https://docs.dropboxapi.com/dropbox-api/docs/get-started/tutorial/app-console#status).

### Configure Docmost

```shell
INTEGRATION_DROPBOX_CLIENT_ID=<app-key>
INTEGRATION_DROPBOX_CLIENT_SECRET=<app-secret>
```

Set `APP_URL` to your Docmost base address without a path and restart Docmost. The registered redirect URI must match the callback URL generated from `APP_URL`.

Then [install Dropbox in your workspace](/self-hosting/integrations#install-and-connect). Docmost requests offline access during sign-in so it can refresh each user's connection automatically. Use the app key and secret above; members connect through OAuth in Docmost.

## Connect your account

Open **Settings** > **Account** > **Connections**, choose **Connect** beside **Dropbox**, and sign in. You can also connect from a Dropbox block on a page. Each member uses their own account; installing the integration connects the administrator's account only for that administrator.

## Add files and folders to a page

Type `/dropbox` to open the picker. Browse folders or use the search field to find files and folders. Use the checkboxes to select items, choose **Embed** or **Mention**, and select **Insert**.

Embedded files display a preview when supported. Multiple files share a block with arrows to move between them. Choose **Expand preview** for a larger view, or **Open in Dropbox** to open the file in Dropbox. Large files or unsupported formats can be opened in Dropbox.

PDF previews start in **Fit to width** mode and scroll within the block or preview dialog. Use the zoom controls to change the size, choose **Fit to page** to see the whole page, and use the page arrows to move through the document.

Embedded folders start in **List view**. Choose **Gallery view** to show tiles with thumbnails where available. Open subfolders to browse their contents, use the folder path to go back, and search within the current folder. Select a file to preview it and use **Load more** when more results are available.

You can also paste a [supported link](#supported-links) into a paragraph and choose **Card**, **Mention**, or **Embed** in **Paste as**. While editing an embed, use **Block options** to convert it to a mention or remove it. Resize a file preview by dragging its edge or corner.

Manage files, folders, and sharing in Dropbox. The integration provides read-only access from Docmost.

## What readers see

Sharing a Docmost page does not grant access to its Dropbox content. Folder listings, search results, thumbnails, and file previews use the reader's own connected account.

| Reader | Display |
|--------|---------|
| Connected, with access | Files and folders available to that reader |
| Not connected | A prompt to connect their Dropbox account |
| Connected, without access | An access-denied message |
| Viewing a public shared page | Generic links, without private previews or folder contents |

HTML, Markdown, and Word exports contain links rather than copies of the external files. For items selected in Docmost, links on public pages and in these exports open Dropbox home. Connected readers inside the workspace can open the item itself with **Open in Dropbox**. For cards and mentions, see the [integration guide](/self-hosting/integrations#cards-and-mentions).

## Supported links

| Link | Example |
|------|---------|
| Shared file | `https://www.dropbox.com/scl/fi/abc123/Report.pdf?rlkey=example&dl=0` |
| Shared folder | `https://www.dropbox.com/scl/fo/abc123?rlkey=example&dl=0` |
| Older shared file | `https://www.dropbox.com/s/abc123/Report.pdf?dl=0` |
| Older shared folder | `https://www.dropbox.com/sh/abc123/example?dl=0` |
| Folder in your account | `https://www.dropbox.com/home/Projects` |
| File opened from your account | `https://www.dropbox.com/home/Projects?preview=Report.pdf` |

Keep any `rlkey` parameter when copying a shared link. Account paths under `/home/` are resolved in the connected account; use the picker when a folder has a different location for another member. Shared items must be available in the connected account. A shared link alone does not grant access through Docmost.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Dropbox is missing from **Connections** | A workspace administrator must [install Dropbox](/self-hosting/integrations#install-and-connect). Check that the workspace has an Enterprise license. |
| Installation reports a missing environment variable | Set the app key as `INTEGRATION_DROPBOX_CLIENT_ID` and the app secret as `INTEGRATION_DROPBOX_CLIENT_SECRET`, then restart Docmost. |
| OAuth fails or the redirect URI is rejected | Check the app credentials and registered callback URL against `APP_URL`. |
| Sign-in reports an invalid scope or missing permission | Enable all four scopes above, save the permissions, and reconnect the account in Docmost. |
| Only the app creator can connect | Enable additional development users in the Dropbox App Console. |
| **Connection expired** | Choose **Reconnect** under **Connections**. |
| A file or shared folder is missing | Confirm that it is available in your connected Dropbox account. If a shared folder has not been added to your Dropbox, add it there and browse again. An app created with **App folder** access needs to be replaced with a **Full Dropbox** app. |
| You do not have access to an item | Open it in Dropbox with your connected account and ask its owner to grant that account access. |
| **Preview not available** | Choose **Open in Dropbox** to view the file there. |
| Folder results have expired | Choose **Refresh** in the folder block and search or browse again. |

For connection and uninstall steps, see [Integrations](/self-hosting/integrations).
