---
sidebar_position: 3
tags:
  - Business
  - Enterprise
---

# OIDC
Docmost supports authentication through OpenID Connect (OIDC), allowing integration with any identity provider that supports the OIDC standard.

<p align="center">
<img src="/docs/img/oidc-auth.png" width="350"/>
</p>

### How to configure OpenID Connect (OIDC):

1. **Navigate to Security Settings**
    - Go to **Settings** → **Security & SSO** in your Docmost dashboard.

2. **Create a New SSO Integration**
    - Click on the **"Create SSO"** button.
    - Select **"OpenID (OIDC)"** from the dropdown menu. This opens a configuration popup.

3. **Configure Your OIDC Integration**
    - Enter a descriptive **Display Name** for this integration (e.g., "Company SSO").
    - Copy the provided **Callback URL**. You’ll need to add this URL to your OIDC provider’s allowed redirect URIs.

4. **Enter Your OIDC Provider Details**
    - **Issuer URL:** Provide the Issuer URL from your OIDC provider.
    - **Client ID:** Paste the Client ID obtained from your OIDC provider.
    - **Client Secret:** Paste the Client Secret obtained from your OIDC provider.

5. **Additional Configuration Options**
    - To automatically provision users upon their first login, enable the **"Allow Signup"** toggle.
    - To activate this integration immediately, enable the **"Enabled"** toggle.

6. **Save Your Configuration**
    - Click **"Save"** to apply your settings.

After successful configuration, your OIDC provider will appear as an available login method on the Docmost login page. Users can now authenticate through your configured OIDC integration.

## Verified Email Addresses

The first time someone signs in through your OIDC provider, Docmost uses their email address to find their account or invitation. If the provider sends `email_verified: false` for that address, the result depends on what the address belongs to in Docmost:

- **An existing account:** Docmost refuses the sign-in with the error code `email_not_verified`. Accounts created through SCIM can still sign in if your provider uses the same ID for SCIM and OIDC, as Authentik does by default.
- **An invitation:** The person has to sign in from the link in their invitation email. From the login page, Docmost refuses the sign-in with the same error code.
- **Neither:** The person can join as usual if **Allow signup** is on.

Anyone who has already signed in through the provider can still sign in. Docmost keeps their current email address until the provider marks the new one as verified.

If your provider doesn't send `email_verified`, Docmost accepts the address. The exception is Microsoft Entra ID with a shared issuer URL, described below.

### Fixing `email_not_verified` Errors

- **Keycloak:** Turn on **Email verified** for the user. If your users come from LDAP or another identity provider, turn on **Trust Email** there instead. With another identity provider, people who already have a Keycloak account are only updated if **Sync mode** is **Force**, and addresses the provider itself marks as unverified stay unverified.
- **Authentik:** Since version 2025.10, Authentik sends `email_verified: false` for every user by default. If users can't choose or change their own email address in Authentik, [add a custom email scope mapping](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/verify-email-address/) that returns `True`.
- **Microsoft Entra ID:** Use your own tenant's issuer URL, `https://login.microsoftonline.com/<tenant-id>/v2.0`. With the shared `/common` and `/organizations` URLs, users of any Microsoft tenant can sign in. Docmost therefore treats their addresses as unverified. If guests already sign in through a shared URL, add a new provider with your tenant's URL and delete the old one instead of editing it. Guests have a different ID in your tenant, so after an edit Docmost would refuse them with `identity_mismatch`.

## Group Synchronization

### How Group Sync Works

When group synchronization is enabled, Docmost automatically manages user group memberships based on the group claims returned by your OIDC provider on each login.

Docmost reads groups from the `groups` or `roles` claim in the userinfo response. The claim can be an array of strings or a single comma- or semicolon-separated string.

⚠️ **Groups must be pre-created in Docmost**: OIDC group synchronization does NOT create new groups. You must manually create groups in Docmost with names that match the values returned by your IdP. Matching is case-insensitive.

### Setting Up Group Sync

1. **Configure your OIDC Provider** to include a `groups` (or `roles`) claim in the userinfo response or ID token. Most providers (Okta, Keycloak, Auth0, Microsoft Entra ID) require an explicit scope or claim mapping to be added.

2. **Create Groups in Docmost**:
   ```
   Example OIDC groups claim:
   {
     "groups": ["Engineering", "Marketing", "HR-Team"]
   }

   Create corresponding Docmost groups:
   - Engineering
   - Marketing
   - HR-Team
   ```
   Learn more about Docmost [Groups Documentation](/user-guide/groups).

3. **Enable Group Sync** in the OIDC provider configuration.
