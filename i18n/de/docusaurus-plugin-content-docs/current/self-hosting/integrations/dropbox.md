---
sidebar_position: 9
tags:
  - enterprise
---

# Dropbox

Durchsuchen Sie Dropbox, betten Sie Dateien ein und zeigen Sie Ordner als Listen oder Galerien auf Docmost-Seiten an. Diese Integration erfordert Docmost Enterprise. Jeder Leser verbindet sein eigenes Dropbox-Konto und sieht nur Inhalte, die diesem Konto zur Verfügung stehen.

## Einrichtung {#set-up}

### App registrieren {#register-the-app}

1. Erstellen Sie in der [Dropbox App Console](https://www.dropbox.com/developers/apps) eine App mit **Scoped access** und **Full Dropbox**. Mit [Full Dropbox](https://docs.dropboxapi.com/dropbox-api/docs/oauth#content-access) kann Docmost vorhandene Dateien und Ordner im jeweiligen verbundenen Konto durchsuchen.
2. Fügen Sie unter **Settings** > **OAuth 2** > **Redirect URIs** folgende URI hinzu:

   ```text
   https://docmost.example.com/api/integrations/oauth/dropbox/callback
   ```

   Ersetzen Sie `https://docmost.example.com` durch Ihre Docmost-URL (`APP_URL`).

3. Aktivieren Sie unter **Permissions** diese Berechtigungen und speichern Sie:

   | Berechtigung | Zweck |
   |--------------|-------|
   | `account_info.read` | Verbundenes Konto identifizieren |
   | `files.metadata.read` | Ordner durchsuchen, Dateidetails lesen und suchen |
   | `files.content.read` | Dateivorschauen und Vorschaubilder anzeigen |
   | `sharing.read` | Freigabelinks auflösen |

4. Kopieren Sie **App key** und **App secret** aus **Settings** > **Credentials**. Aktivieren Sie für Tests mit anderen Konten **Development users** > **Enable additional users**. Siehe [Anleitung zur Dropbox-Konsole](https://docs.dropboxapi.com/dropbox-api/docs/get-started/tutorial/app-console).

Folgen Sie für einen breiteren Einsatz dem [Freigabeprozess für den Produktivbetrieb](https://docs.dropboxapi.com/dropbox-api/docs/get-started/tutorial/app-console#status) von Dropbox.

### Docmost konfigurieren {#configure-docmost}

```shell
INTEGRATION_DROPBOX_CLIENT_ID=<app-key>
INTEGRATION_DROPBOX_CLIENT_SECRET=<app-secret>
```

Setzen Sie `APP_URL` auf Ihre Docmost-Basisadresse ohne Pfad und starten Sie Docmost neu. Die registrierte Weiterleitungs-URI muss mit der aus `APP_URL` erzeugten Callback-URL übereinstimmen.

[Installieren Sie anschließend Dropbox in Ihrem Arbeitsbereich](/self-hosting/integrations#install-and-connect). Docmost fordert bei der Anmeldung Offline-Zugriff an, um die Verbindung jedes Benutzers automatisch erneuern zu können. Verwenden Sie den App-Schlüssel und das App-Secret oben. Mitglieder verbinden sich in Docmost über OAuth.

## Konto verbinden {#connect-your-account}

Öffnen Sie **Einstellungen** > **Konto** > **Verbindungen**, wählen Sie bei **Dropbox** die Option **Verbinden** und melden Sie sich an. Sie können Ihr Konto auch über einen Dropbox-Block auf einer Seite verbinden. Jedes Mitglied verwendet sein eigenes Konto. Die Installation verbindet das Konto des Administrators nur für diesen Administrator.

## Dateien und Ordner zu einer Seite hinzufügen {#add-files-and-folders-to-a-page}

Geben Sie `/dropbox` ein, um die Auswahl zu öffnen. Navigieren Sie durch Ordner oder suchen Sie über das Suchfeld nach Dateien und Ordnern. Wählen Sie Elemente über die Kontrollkästchen aus, wählen Sie **Einbetten** oder **Erwähnung** und anschließend **Einfügen**.

Eingebettete Dateien zeigen eine Vorschau, sofern diese unterstützt wird. Mehrere Dateien teilen sich einen Block, zwischen den Dateien wechseln Sie mit Pfeilen. Wählen Sie **Vorschau vergrößern** für eine größere Ansicht oder **In Dropbox öffnen**, um die Datei in Dropbox zu öffnen. Große Dateien oder nicht unterstützte Formate können Sie in Dropbox öffnen.

PDF-Vorschauen beginnen im Modus **An Breite anpassen** und lassen sich innerhalb des Blocks oder Vorschaudialogs scrollen. Ändern Sie die Größe mit den Zoom-Steuerelementen, wählen Sie **An Seite anpassen**, um die ganze Seite zu sehen, und wechseln Sie mit den Seitenpfeilen durch das Dokument.

Eingebettete Ordner erscheinen zunächst in der **Listenansicht**. Wählen Sie **Galerieansicht**, um Kacheln mit Vorschaubildern anzuzeigen, sofern diese verfügbar sind. Öffnen Sie Unterordner, navigieren Sie über den Ordnerpfad zurück und suchen Sie innerhalb des aktuellen Ordners. Wählen Sie eine Datei aus, um ihre Vorschau zu öffnen, und **Mehr laden**, wenn weitere Ergebnisse verfügbar sind.

Sie können auch einen [unterstützten Link](#supported-links) in einen Absatz einfügen und unter **Einfügen als** die Option **Karte**, **Erwähnung** oder **Einbetten** wählen. Beim Bearbeiten einer Einbettung können Sie diese über **Blockoptionen** in eine Erwähnung umwandeln oder entfernen. Ziehen Sie eine Kante oder Ecke einer Dateivorschau, um ihre Größe zu ändern.

Verwalten Sie Dateien, Ordner und Freigaben in Dropbox. Die Integration bietet Lesezugriff aus Docmost.

## Was Leser sehen {#what-readers-see}

Das Teilen einer Docmost-Seite gewährt keinen Zugriff auf ihre Dropbox-Inhalte. Ordnerinhalte, Suchergebnisse, Vorschaubilder und Dateivorschauen werden über das eigene verbundene Konto des Lesers geladen.

| Leser | Darstellung |
|-------|-------------|
| Konto verbunden, mit Zugriff | Dateien und Ordner, die diesem Leser zur Verfügung stehen |
| Konto nicht verbunden | Aufforderung, das eigene Dropbox-Konto zu verbinden |
| Konto verbunden, ohne Zugriff | Meldung über fehlende Zugriffsberechtigung |
| Besucher einer öffentlich geteilten Seite | Allgemeine Links ohne private Vorschauen oder Ordnerinhalte |

HTML-, Markdown- und Word-Exporte enthalten Links statt Kopien der externen Dateien. Bei in Docmost ausgewählten Elementen öffnen Links auf öffentlich geteilten Seiten und in diesen Exporten die Dropbox-Startseite. Verbundene Leser im Arbeitsbereich können das Element selbst über **In Dropbox öffnen** aufrufen. Informationen zu Karten und Erwähnungen finden Sie in der [Integrationsanleitung](/self-hosting/integrations#cards-and-mentions).

## Unterstützte Links {#supported-links}

| Link | Beispiel |
|------|----------|
| Freigegebene Datei | `https://www.dropbox.com/scl/fi/abc123/Report.pdf?rlkey=example&dl=0` |
| Freigegebener Ordner | `https://www.dropbox.com/scl/fo/abc123?rlkey=example&dl=0` |
| Älterer Dateifreigabelink | `https://www.dropbox.com/s/abc123/Report.pdf?dl=0` |
| Älterer Ordnerfreigabelink | `https://www.dropbox.com/sh/abc123/example?dl=0` |
| Ordner in Ihrem Konto | `https://www.dropbox.com/home/Projects` |
| Aus Ihrem Konto geöffnete Datei | `https://www.dropbox.com/home/Projects?preview=Report.pdf` |

Behalten Sie beim Kopieren eines Freigabelinks den Parameter `rlkey` bei, falls vorhanden. Kontopfade unter `/home/` werden im verbundenen Konto aufgelöst. Nutzen Sie die Auswahl, wenn ein Ordner für ein anderes Mitglied an einem anderen Ort liegt. Freigegebene Elemente müssen im verbundenen Konto verfügbar sein. Ein Freigabelink allein gewährt keinen Zugriff über Docmost.

## Fehlerbehebung {#troubleshooting}

| Problem | Lösung |
|---------|--------|
| Dropbox fehlt unter **Verbindungen** | Ein Arbeitsbereich-Administrator muss [Dropbox installieren](/self-hosting/integrations#install-and-connect). Prüfen Sie, ob der Arbeitsbereich eine Enterprise-Lizenz hat. |
| Bei der Installation fehlt eine Umgebungsvariable | Setzen Sie den App-Schlüssel als `INTEGRATION_DROPBOX_CLIENT_ID` und das App-Secret als `INTEGRATION_DROPBOX_CLIENT_SECRET`. Starten Sie anschließend Docmost neu. |
| OAuth schlägt fehl oder die Weiterleitungs-URI wird abgelehnt | Prüfen Sie die App-Zugangsdaten und die registrierte Callback-URL anhand von `APP_URL`. |
| Die Anmeldung meldet eine ungültige oder fehlende Berechtigung | Aktivieren Sie alle vier Berechtigungen oben, speichern Sie und verbinden Sie das Konto in Docmost erneut. |
| Nur der Ersteller der App kann sich verbinden | Aktivieren Sie zusätzliche Entwicklungsbenutzer in der Dropbox App Console. |
| **Verbindung abgelaufen** | Wählen Sie unter **Verbindungen** die Option **Erneut verbinden**. |
| Eine Datei oder ein freigegebener Ordner fehlt | Prüfen Sie, ob das Element in Ihrem verbundenen Dropbox-Konto verfügbar ist. Falls ein freigegebener Ordner noch nicht zu Ihrer Dropbox hinzugefügt wurde, fügen Sie ihn dort hinzu und navigieren Sie erneut. Eine App mit **App folder**-Zugriff muss durch eine App mit **Full Dropbox** ersetzt werden. |
| Sie haben keinen Zugriff auf ein Element | Öffnen Sie es in Dropbox mit Ihrem verbundenen Konto und bitten Sie den Eigentümer, diesem Konto Zugriff zu gewähren. |
| **Vorschau nicht verfügbar** | Wählen Sie **In Dropbox öffnen**, um die Datei dort anzuzeigen. |
| Ordnerergebnisse sind abgelaufen | Wählen Sie im Ordnerblock **Aktualisieren** und suchen oder navigieren Sie erneut. |

Schritte zum Verbinden und Deinstallieren finden Sie unter [Integrationen](/self-hosting/integrations).
