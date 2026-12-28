---
sidebar_position: 3
tags:
  - Business
  - Enterprise
---

# OIDC

Docmost unterstützt die Authentifizierung über OpenID Connect (OIDC) und ermöglicht so die Integration mit jedem Identitätsanbieter, der den OIDC-Standard unterstützt.

<p align="center">
<img src="/docs/img/oidc-auth.png" width="350"/>
</p>

### So konfigurieren Sie OpenID Connect (OIDC):

1. **Navigieren Sie zu den Sicherheitseinstellungen**
    - Gehen Sie in Ihrem Docmost-Dashboard zu **Settings** → **Security & SSO**.

2. **Erstellen Sie eine neue SSO-Integration**
    - Klicken Sie auf die Schaltfläche **"Create SSO"**.
    - Wählen Sie **"OpenID (OIDC)"** aus dem Dropdown-Menü. Dadurch wird ein Konfigurations-Popup geöffnet.

3. **Konfigurieren Sie Ihre OIDC-Integration**
    - Geben Sie einen aussagekräftigen **Display Name** für diese Integration ein (z. B. „Company SSO“).
    - Kopieren Sie die bereitgestellte **Callback URL**. Sie müssen diese URL zu den zulässigen Redirect-URIs Ihres OIDC-Anbieters hinzufügen.

4. **Geben Sie die Details Ihres OIDC-Anbieters ein**
    - **Issuer URL:** Geben Sie die Issuer-URL Ihres OIDC-Anbieters an.
    - **Client ID:** Fügen Sie die von Ihrem OIDC-Anbieter erhaltene Client-ID ein.
    - **Client Secret:** Fügen Sie das von Ihrem OIDC-Anbieter erhaltene Client-Secret ein.

5. **Zusätzliche Konfigurationsoptionen**
    - Um Benutzer bei ihrer ersten Anmeldung automatisch zu provisionieren, aktivieren Sie den Schalter **"Allow Signup"**.
    - Um diese Integration sofort zu aktivieren, aktivieren Sie den Schalter **"Enabled"**.

6. **Speichern Sie Ihre Konfiguration**
    - Klicken Sie auf **"Save"**, um Ihre Einstellungen anzuwenden.

Nach erfolgreicher Konfiguration erscheint Ihr OIDC-Anbieter als verfügbare Anmeldemethode auf der Anmeldeseite von Docmost. Benutzer können sich nun über Ihre konfigurierte OIDC-Integration authentifizieren.

## Verifizierte E-Mail-Adressen

Wenn sich jemand zum ersten Mal über Ihren OIDC-Anbieter anmeldet, sucht Docmost anhand der E-Mail-Adresse nach dem Konto oder der Einladung dieser Person. Sendet der Anbieter für diese Adresse `email_verified: false`, hängt das Ergebnis davon ab, wozu die Adresse in Docmost gehört:

- **Zu einem bestehenden Konto:** Docmost lehnt die Anmeldung mit dem Fehlercode `email_not_verified` ab. Bei Konten, die über SCIM erstellt wurden, funktioniert die Anmeldung trotzdem, wenn Ihr Anbieter für SCIM und OIDC dieselbe ID verwendet. Bei Authentik ist das standardmäßig der Fall.
- **Zu einer Einladung:** Die Person muss sich über den Link in ihrer Einladungs-E-Mail anmelden. Über die Anmeldeseite lehnt Docmost die Anmeldung mit demselben Fehlercode ab.
- **Zu keinem von beiden:** Die Person kann wie gewohnt beitreten, wenn **Registrierung erlauben** aktiviert ist.

Wer sich bereits über den Anbieter angemeldet hat, kann sich weiterhin anmelden. Docmost behält die bisherige E-Mail-Adresse bei, bis der Anbieter die neue als verifiziert kennzeichnet.

Sendet Ihr Anbieter kein `email_verified`, akzeptiert Docmost die Adresse. Die Ausnahme ist Microsoft Entra ID mit einer gemeinsamen Issuer-URL (siehe unten).

### Fehler `email_not_verified` beheben

- **Keycloak:** Aktivieren Sie **Email verified** für den Benutzer. Wenn Ihre Benutzer aus LDAP oder von einem anderen Identitätsanbieter stammen, aktivieren Sie stattdessen dort **Trust Email**. Bei einem anderen Identitätsanbieter werden Personen, die bereits ein Keycloak-Konto haben, nur aktualisiert, wenn **Sync mode** auf **Force** steht. Adressen, die der Anbieter selbst als nicht verifiziert kennzeichnet, bleiben nicht verifiziert.
- **Authentik:** Seit Version 2025.10 sendet Authentik standardmäßig für jeden Benutzer `email_verified: false`. Wenn Benutzer ihre E-Mail-Adresse in Authentik nicht selbst wählen oder ändern können, [fügen Sie ein eigenes E-Mail-Scope-Mapping hinzu](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/verify-email-address/), das `True` zurückgibt.
- **Microsoft Entra ID:** Verwenden Sie die Issuer-URL Ihres eigenen Mandanten, `https://login.microsoftonline.com/<tenant-id>/v2.0`. Über die gemeinsamen URLs `/common` und `/organizations` können sich Benutzer beliebiger Microsoft-Mandanten anmelden. Docmost behandelt ihre Adressen deshalb als nicht verifiziert. Wenn sich Gäste bereits über eine gemeinsame URL anmelden, fügen Sie einen neuen Anbieter mit der URL Ihres Mandanten hinzu und löschen Sie den alten, statt ihn zu bearbeiten. Gäste haben in Ihrem Mandanten eine andere ID, deshalb würde Docmost sie nach einer Bearbeitung mit `identity_mismatch` ablehnen.

## Gruppensynchronisierung

### Wie die Gruppensynchronisierung funktioniert

Wenn die Gruppensynchronisierung aktiviert ist, verwaltet Docmost die Gruppenmitgliedschaften der Benutzer automatisch auf Basis der Gruppen-Claims, die bei jeder Anmeldung von Ihrem OIDC-Anbieter zurückgegeben werden.

Docmost liest Gruppen aus dem `groups`- oder `roles`-Claim in der userinfo-Antwort. Der Claim kann ein Array von Zeichenfolgen oder eine einzelne durch Kommas oder Semikolons getrennte Zeichenfolge sein.

⚠️ **Gruppen müssen in Docmost vorab erstellt werden**: Die OIDC-Gruppensynchronisierung erstellt KEINE neuen Gruppen. Sie müssen Gruppen in Docmost manuell mit Namen erstellen, die den von Ihrem IdP zurückgegebenen Werten entsprechen. Die Zuordnung erfolgt ohne Berücksichtigung der Groß-/Kleinschreibung.

### Einrichten der Gruppensynchronisierung

1. **Konfigurieren Sie Ihren OIDC-Anbieter** so, dass er einen `groups`- (oder `roles`-)Claim in der userinfo-Antwort oder im ID-Token enthält. Die meisten Anbieter (Okta, Keycloak, Auth0, Microsoft Entra ID) erfordern das Hinzufügen eines expliziten Scopes oder Claim-Mappings.

2. **Erstellen Sie Gruppen in Docmost**:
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
   Erfahren Sie mehr in der Docmost-[Dokumentation zu Gruppen](/user-guide/groups).

3. **Aktivieren Sie die Gruppensynchronisierung** in der Konfiguration des OIDC-Anbieters.
