---
sidebar_position: 8
tags:
  - enterprise
---

# Box

Durchsuchen Sie Box, betten Sie Dateien ein und zeigen Sie Ordner als Listen oder Galerien auf Docmost-Seiten an. Diese Integration erfordert Docmost Enterprise. Jeder Leser verbindet sein eigenes Box-Konto und sieht nur Inhalte, auf die er in Box zugreifen kann.

## Einrichtung {#set-up}

Verwenden Sie zum Registrieren der App ein Box-Enterprise-Konto mit Zugriff auf die Developer Console. Für Tests empfehlen wir, ein eigenes [Box-Developer-Konto](https://account.box.com/signup/developer) zu erstellen.

:::tip Developer-Konto für Tests erstellen

Ein reguläres Box-Individual-Konto ist nicht dasselbe wie ein Developer-Konto. Verwenden Sie den Registrierungslink oben. Falls Sie bereits ein Box-Konto haben, öffnen Sie den Link in einem privaten Fenster oder Inkognitofenster und verwenden Sie eine E-Mail-Adresse, die noch nicht bei Box registriert ist. Siehe [Box-Hinweise zu den Kontotypen](https://community.box.com/sdks-and-tools-7/box-developers-page-can-t-save-any-configuration-35195?postid=86873).

Das Developer-Konto dient zum Registrieren Ihrer OAuth-Test-App. Jedes Docmost-Mitglied verbindet weiterhin sein eigenes Box-Konto.

:::

### App registrieren {#register-the-app}

1. Öffnen Sie die [Box Developer Console](https://app.box.com/developers/console). Wählen Sie **New App**, dann **User** für OAuth 2.0 und erstellen Sie die App. Siehe [OAuth-Einrichtung bei Box](https://developer.box.com/guides/authentication/oauth2/oauth2-setup).
2. Fügen Sie unter **Configuration** diese **OAuth 2.0 Redirect URI** hinzu:

   ```text
   https://docmost.example.com/api/integrations/oauth/box/callback
   ```

   Ersetzen Sie `https://docmost.example.com` durch Ihre Docmost-URL (`APP_URL`).

3. Aktivieren Sie unter **Application Scopes** nur die Berechtigung **Read all files and folders stored in Box** (`root_readonly`) und speichern Sie. Docmost fordert diese [Berechtigung für Lesezugriff](https://developer.box.com/guides/api-calls/permissions-and-errors/scopes#read-all-files-and-folders) an.
4. Kopieren Sie **Client ID** und **Client Secret** der App aus **Configuration**.

### Docmost konfigurieren {#configure-docmost}

```shell
INTEGRATION_BOX_CLIENT_ID=<client-id>
INTEGRATION_BOX_CLIENT_SECRET=<client-secret>
```

Setzen Sie `APP_URL` auf Ihre Docmost-Basisadresse ohne Pfad und starten Sie Docmost neu. Die registrierte Weiterleitungs-URI muss mit der aus `APP_URL` erzeugten Callback-URL übereinstimmen.

[Installieren Sie anschließend Box in Ihrem Arbeitsbereich](/self-hosting/integrations#install-and-connect).

## Konto verbinden {#connect-your-account}

Öffnen Sie **Einstellungen** > **Konto** > **Verbindungen**, wählen Sie bei **Box** die Option **Verbinden** und melden Sie sich an. Sie können Ihr Konto auch über einen Box-Block auf einer Seite verbinden. Jedes Mitglied verwendet sein eigenes Konto. Die Installation verbindet das Konto des Administrators nur für diesen Administrator.

## Dateien und Ordner zu einer Seite hinzufügen {#add-files-and-folders-to-a-page}

Geben Sie `/box` ein, um die Auswahl zu öffnen. Navigieren Sie durch Ordner oder suchen Sie über das Suchfeld nach Dateien und Ordnern. Wählen Sie Elemente über die Kontrollkästchen aus, wählen Sie **Einbetten** oder **Erwähnung** und anschließend **Einfügen**.

Eingebettete Dateien zeigen eine Vorschau. Mehrere Dateien teilen sich einen Block, zwischen den Dateien wechseln Sie mit Pfeilen. Wählen Sie **Vorschau vergrößern** für eine größere Ansicht oder **In Box öffnen**, um die Datei in Box zu öffnen. Ob eine Vorschau verfügbar ist, hängt von der Datei und Ihren Box-Berechtigungen ab.

Box Notes (`.boxnote`) und Box Canvas (`.boxcanvas`) haben in dieser Integration keine Vorschau innerhalb der Seite. Sie zeigen **Vorschau nicht verfügbar** mit der Schaltfläche **In Box öffnen**.

Eingebettete Ordner erscheinen zunächst in der **Listenansicht**. Wählen Sie **Galerieansicht**, um Kacheln mit Vorschaubildern anzuzeigen, sofern diese verfügbar sind. Öffnen Sie Unterordner, navigieren Sie über den Ordnerpfad zurück und suchen Sie innerhalb des aktuellen Ordners. Wählen Sie eine Datei aus, um ihre Vorschau zu öffnen, und **Mehr laden**, wenn weitere Ergebnisse verfügbar sind.

Sie können auch einen [unterstützten Link](#supported-links) in einen Absatz einfügen und unter **Einfügen als** die Option **Karte**, **Erwähnung** oder **Einbetten** wählen. Beim Bearbeiten einer Einbettung können Sie diese über **Blockoptionen** in eine Erwähnung umwandeln oder entfernen. Ziehen Sie eine Kante oder Ecke einer Dateivorschau, um ihre Größe zu ändern.

Verwalten Sie Dateien, Ordner und Freigaben in Box. Die Integration bietet Lesezugriff aus Docmost.

## Was Leser sehen {#what-readers-see}

Das Teilen einer Docmost-Seite gewährt keinen Zugriff auf ihre Box-Inhalte. Ordnerinhalte, Suchergebnisse, Vorschaubilder und Dateivorschauen werden über das eigene verbundene Konto des Lesers geladen.

| Leser | Darstellung |
|-------|-------------|
| Konto verbunden, mit Zugriff | Dateien und Ordner, die diesem Leser zur Verfügung stehen |
| Konto nicht verbunden | Aufforderung, das eigene Box-Konto zu verbinden |
| Konto verbunden, ohne Zugriff | Meldung über fehlende Zugriffsberechtigung |
| Besucher einer öffentlich geteilten Seite | Allgemeine Links ohne private Vorschauen oder Ordnerinhalte |

HTML-, Markdown- und Word-Exporte enthalten Links zu Box statt Kopien der externen Dateien. Informationen zu Karten und Erwähnungen finden Sie in der [Integrationsanleitung](/self-hosting/integrations#cards-and-mentions).

## Unterstützte Links {#supported-links}

| Link | Beispiel |
|------|----------|
| Datei | `https://app.box.com/file/123456789` |
| Box-Notiz | `https://app.box.com/notes/123456789` |
| Ordner | `https://app.box.com/folder/123456789` |
| Freigegebene Datei oder freigegebener Ordner | `https://app.box.com/s/abc123` |

Box-Subdomains von Organisationen werden ebenfalls unterstützt. Ein Freigabelink ersetzt weder die Box-Verbindung des Lesers noch gewährt er dessen Konto Zugriff über Docmost.

## Fehlerbehebung {#troubleshooting}

| Problem | Lösung |
|---------|--------|
| Box zeigt **Some changes on the Configuration Page could not be saved** oder meldet **Unexpected error** | Prüfen Sie die Kontoanforderungen unter [Einrichtung](#set-up). Ein reguläres Individual-Konto hat möglicherweise keinen Entwicklerzugriff. Falls das Speichern weiterhin fehlschlägt, wenden Sie sich mit der App-ID und den Details der fehlgeschlagenen Anfrage an den Box-Support. |
| Box fehlt unter **Verbindungen** | Ein Arbeitsbereich-Administrator muss [Box installieren](/self-hosting/integrations#install-and-connect). Prüfen Sie, ob der Arbeitsbereich eine Enterprise-Lizenz hat. |
| Bei der Installation fehlt eine Umgebungsvariable | Setzen Sie beide Box-Zugangsdaten und starten Sie Docmost neu. Verwenden Sie Client-ID und Client-Secret der App. |
| OAuth schlägt fehl oder die Weiterleitungs-URI wird abgelehnt | Prüfen Sie App-Typ, Zugangsdaten, die Berechtigung `root_readonly` und die Callback-URL anhand von `APP_URL`. |
| **Verbindung abgelaufen** | Wählen Sie unter **Verbindungen** die Option **Erneut verbinden**. Verbinden Sie das Konto auch nach Änderungen an den App-Berechtigungen erneut. |
| Sie haben keinen Zugriff auf ein Element | Öffnen Sie es in Box mit Ihrem verbundenen Konto. Bitten Sie den Eigentümer, diesem Konto Zugriff zu gewähren, und laden Sie die Docmost-Seite neu. |
| Ein Element wurde verschoben oder gelöscht | Prüfen Sie seinen Speicherort in Box und wählen Sie es bei Bedarf erneut in der Auswahl aus. |
| **Vorschau nicht verfügbar** | Wählen Sie **In Box öffnen**, um die Datei dort anzuzeigen. |
| Ordnerergebnisse sind abgelaufen | Wählen Sie im Ordnerblock **Aktualisieren** und suchen oder navigieren Sie erneut. |

Schritte zum Verbinden und Deinstallieren finden Sie unter [Integrationen](/self-hosting/integrations).
