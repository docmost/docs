---
sidebar_position: 8
tags:
  - business
  - enterprise
---

import SlackManifest from '@site/docs/self-hosting/integrations/_slack-manifest.mdx';

# Slack

Search Docmost from Slack, save messages to pages, and preview links in both apps.

:::note
Slack is currently disabled in Docmost. Only follow these steps if your version includes Slack under **Settings** > **Integrations**.
:::

## Set up

You need a public HTTPS address for Docmost and permission to create and install apps in Slack. Connect one Slack workspace to one Docmost workspace. Organization-wide installations are unsupported.

### Configure Docmost

1. Open [Your Apps in Slack](https://api.slack.com/apps), choose **Create New App** > **From scratch**, name the app **Docmost**, and select your Slack workspace.
2. In **Basic Information** > **App Credentials**, copy the client ID, client secret, and signing secret. Set the [environment variables](/self-hosting/environment-variables#slack) on the Docmost server.

   ```shell
   APP_URL=https://docmost.example.com
   INTEGRATION_SLACK_CLIENT_ID=<client-id>
   INTEGRATION_SLACK_CLIENT_SECRET=<client-secret>
   INTEGRATION_SLACK_SIGNING_SECRET=<signing-secret>
   ```

3. Use your Docmost base URL without a trailing slash for `APP_URL`. Restart Docmost so it can verify requests from Slack.

### Configure the Slack app

1. In your Slack app settings, open [App Manifest](https://docs.slack.dev/app-manifests/) and select **YAML**. Copy the manifest below and paste it into the editor.

   <details>
     <summary>Show the Slack app manifest</summary>

     <SlackManifest />

   </details>

2. In the Slack editor, replace every `docmost.example.com` with your Docmost hostname. Keep `https://` and the paths in the URLs. Under `unfurl_domains`, use only the hostname from your Docmost page links. Save the manifest.

   Slack uses the values you paste here. It cannot read the environment variables on your Docmost server.

3. Under **Event Subscriptions**, check that Slack has [verified the request URL](https://docs.slack.dev/apis/events-api/using-http-request-urls/).
4. In Docmost, a workspace admin opens **Settings** > **Integrations**, chooses **Install** beside **Slack**, and authorizes the app in the same Slack workspace.

The app uses a shared bot to load previews and send notifications. Members use [Sign in with Slack](https://docs.slack.dev/authentication/sign-in-with-slack/) to link their own accounts.

## Connect your account

Open **Settings** > **Account** > **Connections** in Docmost and choose **Connect** beside **Slack**. Sign in to the Slack workspace your admin connected. Your Slack and Docmost accounts must use the same email address.

You can also run `/docmost help` in Slack and choose **Connect Docmost**. To disconnect only your account, run it again and choose **Disconnect Docmost**. An admin can [uninstall the integration for everyone](/self-hosting/integrations#disconnect-or-uninstall).

## Use Docmost in Slack

In Slack, open the Docmost app’s **Home** tab and choose **Search Docs** or **Create Document**. You can also use the following commands. Only you see the replies.

| Command | What it does |
|---------|--------------|
| `/docmost search onboarding` | Finds pages with “onboarding” in the title. |
| `/docmost recent` | Lists recently updated pages you can access. |
| `/docmost favorites` | Lists your favorite pages. |
| `/docmost ask How do I request a laptop?` | Answers a question using pages you can access. Requires [AI search](/self-hosting/ai/ai-search). |
| `/docmost notify` | Turns on direct messages for mentions, comments, page edits, and verification updates. |
| `/docmost notify off` | Turns off Slack notifications. |
| `/docmost help` | Shows the commands and your account connection options. |

When a comment notification has a **Reply** button, use it to reply in the Docmost thread. You need permission to comment on the page.

## Save a Slack message

Open the message's **More actions** menu and select a shortcut.

- **Create Docmost page** lets you choose a space where you can create pages and edit the suggested title.
- **Add to Docmost page** places the message at the top or bottom of a page you can edit. Choose whether to include the sender, channel, and timestamp.

Saving copies the message text into Docmost. Anyone who can read the destination page can read the copy, even if they cannot access the Slack conversation. Check the page permissions before saving a private message.

## Link previews

### Slack links in Docmost

Paste a message or channel link and choose **Card** or **Mention**. Docmost checks each reader's Slack access. The app also needs access to the conversation. For private channels and direct messages, the reader must be a participant. Slack guests must belong to the channel even if it is public.

### Docmost links in Slack

When you share a page from a space you belong to, everyone in the channel can see the preview, including external participants. It shows the page title, space, author, and last update time. Opening the page still requires access in Docmost.

Docmost skips the preview if the page or any parent page has restrictions, even if you can read it. The pasted URL remains visible and may contain the page title.

## Troubleshooting

| Problem | What to check |
|---------|---------------|
| Slack cannot verify the event URL | Check that Slack can reach `/api/integrations/slack/events` at your public Docmost URL and that the signing secret matches the app. |
| Slack rejects the redirect URL | In **OAuth & Permissions**, check that the redirect URL matches `APP_URL` followed by `/api/integrations/oauth/slack/callback`. |
| The page or space picker stays empty | Under **Interactivity & Shortcuts**, check that both the request URL and **Options Load URL** use `APP_URL` followed by `/api/integrations/slack/interactivity`. |
| Docmost links have no preview in Slack | Check your account connection, the page restrictions, and whether the hostname in the link is listed under **App unfurl domains** in Slack. |
