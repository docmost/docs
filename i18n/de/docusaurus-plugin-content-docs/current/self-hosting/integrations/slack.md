---
sidebar_position: 8
tags:
  - business
  - enterprise
---

import SlackManifest from '@site/docs/self-hosting/integrations/_slack-manifest.mdx';

# Slack

Durchsuchen Sie Docmost direkt in Slack, speichern Sie Nachrichten auf Seiten und zeigen Sie Linkvorschauen in beiden Apps an.

:::note
Slack ist in Docmost derzeit deaktiviert. Folgen Sie dieser Anleitung nur, wenn Ihre Version Slack unter **Einstellungen** > **Integrationen** anzeigt.
:::

## Einrichtung {#set-up}

Sie benötigen eine öffentlich erreichbare HTTPS-Adresse für Docmost und die Berechtigung, Apps in Slack zu erstellen und zu installieren. Verbinden Sie einen Slack-Workspace mit einem Docmost-Arbeitsbereich. Organisationsweite Installationen werden nicht unterstützt.

### Docmost konfigurieren {#configure-docmost}

1. Öffnen Sie [Your Apps in Slack](https://api.slack.com/apps), wählen Sie **Create New App** > **From scratch**, nennen Sie die App **Docmost** und wählen Sie Ihren Slack-Workspace aus.
2. Kopieren Sie unter **Basic Information** > **App Credentials** die Client-ID, das Client-Secret und das Signing Secret. Setzen Sie die [Umgebungsvariablen](/self-hosting/environment-variables#slack) auf dem Docmost-Server.

   ```shell
   APP_URL=https://docmost.example.com
   INTEGRATION_SLACK_CLIENT_ID=<client-id>
   INTEGRATION_SLACK_CLIENT_SECRET=<client-secret>
   INTEGRATION_SLACK_SIGNING_SECRET=<signing-secret>
   ```

3. Verwenden Sie für `APP_URL` die Basis-URL von Docmost ohne abschließenden Schrägstrich. Starten Sie Docmost neu, damit der Server Anfragen von Slack prüfen kann.

### Slack-App konfigurieren {#configure-the-slack-app}

1. Öffnen Sie in den Einstellungen Ihrer Slack-App [App Manifest](https://docs.slack.dev/app-manifests/) und wählen Sie **YAML**. Kopieren Sie das folgende Manifest und fügen Sie es in den Editor ein.

   <details>
     <summary>Manifest der Slack-App anzeigen</summary>

     <SlackManifest />

   </details>

2. Ersetzen Sie im Slack-Editor alle Vorkommen von `docmost.example.com` durch Ihren Docmost-Hostnamen. Behalten Sie `https://` und die Pfade in den URLs bei. Tragen Sie unter `unfurl_domains` nur den Hostnamen aus Ihren Docmost-Seitenlinks ein. Speichern Sie das Manifest.

   Slack verwendet die hier eingefügten Werte und kann die Umgebungsvariablen Ihres Docmost-Servers nicht auslesen.

3. Prüfen Sie unter **Event Subscriptions**, ob Slack die [Anfrage-URL bestätigt hat](https://docs.slack.dev/apis/events-api/using-http-request-urls/).
4. Ein Administrator des Docmost-Arbeitsbereichs öffnet **Einstellungen** > **Integrationen**, wählt neben **Slack** die Option **Installieren** und autorisiert die App im selben Slack-Workspace.

Die App verwendet einen gemeinsamen Bot, um Vorschauen zu laden und Benachrichtigungen zu senden. Mitglieder verbinden ihre eigenen Konten über [Sign in with Slack](https://docs.slack.dev/authentication/sign-in-with-slack/).

## Konto verbinden {#connect-your-account}

Öffnen Sie in Docmost **Einstellungen** > **Konto** > **Verbindungen** und wählen Sie neben **Slack** die Option **Verbinden**. Melden Sie sich bei dem Slack-Workspace an, den Ihr Administrator verbunden hat. Für Ihr Slack-Konto und Ihr Docmost-Konto muss dieselbe E-Mail-Adresse hinterlegt sein.

Sie können auch in Slack `/docmost help` eingeben und **Connect Docmost** wählen. Um nur Ihr Konto zu trennen, geben Sie den Befehl erneut ein und wählen Sie **Disconnect Docmost**. Ein Administrator kann die [Integration für alle deinstallieren](/self-hosting/integrations#disconnect-or-uninstall).

## Docmost in Slack verwenden {#use-docmost-in-slack}

Öffnen Sie in Slack die Registerkarte **Home** der Docmost-App und wählen Sie **Search Docs** oder **Create Document**. Sie können auch die folgenden Befehle verwenden. Die Antworten sind nur für Sie sichtbar.

| Befehl | Funktion |
|--------|----------|
| `/docmost search Einarbeitung` | Findet Seiten mit „Einarbeitung“ im Titel. |
| `/docmost recent` | Zeigt kürzlich aktualisierte Seiten, auf die Sie Zugriff haben. |
| `/docmost favorites` | Zeigt Ihre favorisierten Seiten. |
| `/docmost ask Wie beantrage ich einen Laptop?` | Beantwortet eine Frage anhand der Seiten, auf die Sie Zugriff haben. Erfordert die [AI-Suche](/self-hosting/ai/ai-search). |
| `/docmost notify` | Aktiviert Direktnachrichten zu Erwähnungen, Kommentaren, Seitenänderungen und Seitenverifizierungen. |
| `/docmost notify off` | Deaktiviert Slack-Benachrichtigungen. |
| `/docmost help` | Zeigt die Befehle und die Optionen zum Verbinden und Trennen Ihres Kontos. |

Wenn eine Kommentarbenachrichtigung die Schaltfläche **Reply** enthält, können Sie damit direkt im Docmost-Kommentarverlauf antworten. Sie benötigen die Berechtigung, die Seite zu kommentieren.

## Slack-Nachricht speichern {#save-a-slack-message}

Öffnen Sie das Menü **Weitere Aktionen** der Nachricht und wählen Sie eine Aktion aus.

- Mit **Create Docmost page** wählen Sie einen Bereich, in dem Sie Seiten erstellen dürfen, und können den vorgeschlagenen Titel bearbeiten.
- Mit **Add to Docmost page** fügen Sie die Nachricht am Anfang oder Ende einer Seite ein, die Sie bearbeiten dürfen. Sie entscheiden, ob Absender, Channel und Zeitstempel übernommen werden.

Beim Speichern wird der Nachrichtentext nach Docmost kopiert. Alle Personen mit Lesezugriff auf die Zielseite können die Kopie lesen, auch ohne Zugriff auf die Unterhaltung in Slack. Prüfen Sie die Seitenberechtigungen, bevor Sie eine private Nachricht speichern.

## Linkvorschauen {#link-previews}

### Slack-Links in Docmost {#slack-links-in-docmost}

Fügen Sie einen Link zu einer Nachricht oder einem Channel ein und wählen Sie **Karte** oder **Erwähnung**. Docmost prüft den Slack-Zugriff jeder Person, die die Seite öffnet. Auch die App benötigt Zugriff auf die Unterhaltung. Bei privaten Channels und Direktnachrichten müssen Sie an der Unterhaltung teilnehmen. Slack-Gäste müssen auch bei öffentlichen Channels Mitglied des Channels sein.

### Docmost-Links in Slack {#docmost-links-in-slack}

Wenn Sie eine Seite aus einem Bereich teilen, dem Sie angehören, können alle Personen im Channel die Vorschau sehen, auch externe Teilnehmer. Die Vorschau zeigt Seitentitel, Bereich, Autor und Zeitpunkt der letzten Änderung. Zum Öffnen der Seite sind weiterhin die entsprechenden Berechtigungen in Docmost erforderlich.

Wenn für die Seite oder eine übergeordnete Seite Zugriffsbeschränkungen gelten, zeigt Docmost keine Vorschau an, selbst wenn Sie die Seite lesen dürfen. Die eingefügte URL bleibt sichtbar und kann den Seitentitel enthalten.

## Fehlerbehebung {#troubleshooting}

| Problem | Was Sie prüfen können |
|---------|-----------------------|
| Slack kann die Ereignis-URL nicht bestätigen | Prüfen Sie, ob Slack `/api/integrations/slack/events` unter Ihrer öffentlichen Docmost-URL erreichen kann und ob das Signing Secret zur App gehört. |
| Slack lehnt die Weiterleitungs-URL ab | Prüfen Sie unter **OAuth & Permissions**, ob die Weiterleitungs-URL aus `APP_URL` und dem Pfad `/api/integrations/oauth/slack/callback` besteht. |
| Die Seiten- oder Bereichsauswahl bleibt leer | Prüfen Sie unter **Interactivity & Shortcuts**, ob sowohl die Anfrage-URL als auch die **Options Load URL** aus `APP_URL` und dem Pfad `/api/integrations/slack/interactivity` bestehen. |
| Docmost-Links haben in Slack keine Vorschau | Prüfen Sie Ihre Kontoverbindung, die Seitenbeschränkungen und ob der Hostname des Links in Slack unter **App unfurl domains** aufgeführt ist. |
