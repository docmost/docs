---
sidebar_position: 14
tags:
    - business
    - enterprise
---

# MCP

Docmost stellt einen [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)-Server bereit, der es AI-Assistenten und -Tools ermöglicht, mit den Inhalten Ihres Arbeitsbereichs zu interagieren. Über MCP können AI-Clients Seiten durchsuchen, lesen, erstellen und aktualisieren, Bereiche verwalten und mehr.

Die meisten Clients verbinden sich über OAuth: Sie melden sich bei Docmost an, legen fest, was die Anwendung darf, und es werden keine Zugangsdaten kopiert. Für Clients, die kein OAuth unterstützen, steht weiterhin ein API-Schlüssel zur Verfügung, sofern Ihr Administrator diese Möglichkeit nicht deaktiviert hat.

:::note
MCP ist eine kommerzielle Funktion. Eine aktive Business- oder Enterprise-Lizenz ist erforderlich.
:::

## MCP aktivieren (Admin)

MCP muss von einem Arbeitsbereich-Administrator aktiviert werden, bevor es verwendet werden kann.

1. Gehen Sie zu **Einstellungen** > **KI-Einstellungen**.
2. Klicken Sie auf den Tab **MCP**.
3. Schalten Sie den MCP-Schalter ein.
4. Die **MCP-Server-URL** wird angezeigt. Sie hat das Format `https://YOUR_DOCMOST_URL.com/mcp`.

Nach der Aktivierung kann jedes Arbeitsbereich-Mitglied seine AI-Tools mit dem MCP-Server verbinden.

## MCP-Tools auswählen (Admin)

Als Administrator können Sie Tools für den gesamten Arbeitsbereich aktivieren oder deaktivieren. Änderungen gelten für alle neuen und bestehenden MCP-Verbindungen.

1. Gehen Sie zu **Einstellungen** > **KI-Einstellungen** > **MCP** und stellen Sie sicher, dass MCP aktiviert ist.
2. Klappen Sie unter **Tools** eine Gruppe auf, um einzelne Tools zu aktivieren oder zu deaktivieren. Das Kontrollkästchen neben dem Gruppennamen gilt für die ganze Gruppe, das oberste Kontrollkästchen für alle Tools.
3. Klicken Sie auf **Speichern** und dann auf **Bestätigen**.

Sobald Sie eine eigene Auswahl gespeichert haben, bleiben neu hinzukommende Tools deaktiviert, bis ein Administrator sie für den Arbeitsbereich aktiviert.

## Verbindung über OAuth

Geben Sie Ihrem Client die MCP-Server-URL, den Rest erledigt er selbst: Er registriert sich, leitet Sie zur Anmeldung an Docmost weiter und bittet Sie, ihn zu autorisieren.

Auf dem Autorisierungsbildschirm legen Sie fest, was die Anwendung darf:

| Berechtigung | Bedeutung |
|------|-------------|
| **Lesen** | Inhalte ansehen, ohne Änderungen vorzunehmen |
| **Schreiben** | Inhalte erstellen und ändern |

Die angeforderten Berechtigungen sind standardmäßig ausgewählt. Wenn Sie **Schreiben** abwählen, kann die Anwendung nur die im Arbeitsbereich aktivierten Tools zum Lesen verwenden.

Eine Anwendung kann nie mehr tun als Ihr eigenes Konto. Sie handelt in Ihrem Namen, sodass Bereichs- und Seitenberechtigungen weiterhin gelten.

### claude.ai

1. Gehen Sie zu **Settings** > **Connectors** > **Add custom connector**.
2. Geben Sie Ihre MCP-Server-URL ein: `https://YOUR_DOCMOST_URL.com/mcp`.
3. Klicken Sie auf **Connect** und autorisieren Sie den Connector im Docmost-Fenster, das sich öffnet.

### ChatGPT

Benutzerdefinierte MCP-Plugins erfordern einen kostenpflichtigen ChatGPT-Tarif und funktionieren nur im Web.

1. Gehen Sie zu **Settings** > **Security and login** und aktivieren Sie **Developer mode**.
2. Öffnen Sie [chatgpt.com/plugins](https://chatgpt.com/plugins) und klicken Sie auf die Schaltfläche **+**.
3. Geben Sie einen Namen und eine Beschreibung ein, tragen Sie als Verbindung Ihre MCP-Server-URL ein: `https://YOUR_DOCMOST_URL.com/mcp`, und wählen Sie als Authentifizierung **OAuth**.
4. Klicken Sie auf **Create**. Docmost öffnet sich in einem neuen Fenster, damit Sie sich anmelden und die Verbindung autorisieren können.

### Claude Code

```bash
claude mcp add Docmost --transport http https://YOUR_DOCMOST_URL.com/mcp
```

Führen Sie in Claude Code `/mcp` aus, um den Anmeldevorgang zu starten, und autorisieren Sie Docmost anschließend in Ihrem Browser.

### Cursor, VS Code und andere Clients

Tragen Sie die MCP-Server-URL in die MCP-Konfiguration des Clients ein. Jeder Client, der Remote-MCP-Server mit OAuth unterstützt, fordert Sie bei der ersten Verwendung zur Anmeldung auf.

```json
{
  "mcpServers": {
    "docmost": {
      "url": "https://YOUR_DOCMOST_URL.com/mcp"
    }
  }
}
```

## Autorisierte Anwendungen verwalten

Von Ihnen autorisierte Anwendungen erscheinen unter **Einstellungen** > **API-Schlüssel** > **Autorisierte Apps**, zusammen mit den erteilten Berechtigungen, dem Zeitpunkt der Autorisierung und der letzten Verwendung.

Klicken Sie auf das Löschsymbol, um den Zugriff zu entziehen. Die Anwendung verliert den Zugriff sofort und muss erneut autorisiert werden, um sich wieder zu verbinden.

Die Verbindung bleibt bestehen, solange die Anwendung ihren Zugriff weiter nutzt. Access-Tokens sind kurzlebig und werden automatisch erneuert; eine Anwendung, die 30 Tage lang ungenutzt bleibt, muss erneut autorisiert werden. Auch das Zurücksetzen Ihres Passworts entzieht allen von Ihnen autorisierten Anwendungen den Zugriff.

## OAuth erzwingen (Admin)

Administratoren können festlegen, dass sich jeder MCP-Client über OAuth verbinden muss. Bei selbst gehosteten Instanzen benötigen Sie dafür die Enterprise-Edition.

1. Gehen Sie zu **Einstellungen** > **KI-Einstellungen** > **MCP**.
2. Aktivieren Sie **OAuth erzwingen**.

Ist diese Option aktiv, weist der MCP-Server API-Schlüssel ab. Clients, die OAuth unterstützen, werden stattdessen durch den Anmeldevorgang geführt; Clients, die mit einem API-Schlüssel konfiguriert sind, funktionieren erst wieder, nachdem sie neu verbunden wurden.

## Verbindung über einen API-Schlüssel

Für Clients, die kein OAuth unterstützen, können Sie sich mit einem persönlichen API-Schlüssel authentifizieren. Diese Möglichkeit steht nicht zur Verfügung, wenn **OAuth erzwingen** aktiviert ist.

1. Gehen Sie zu **Einstellungen** > **API-Schlüssel**.
2. Klicken Sie auf **API-Schlüssel erstellen** und geben Sie einen Namen ein.
3. Wählen Sie unter **Berechtigungen** die Option **Schreibgeschützt**, wenn der Client nur Tools zum Lesen verwenden soll. Mit **Lesen und schreiben** erlauben Sie auch Änderungen.
4. Legen Sie fest, wann der Schlüssel abläuft, und klicken Sie auf **Erstellen**.
5. Kopieren Sie den Schlüssel und bewahren Sie ihn sicher auf. Er kann nicht erneut angezeigt werden.

Der Client sendet den Schlüssel als Bearer-Token im Authorization-Header.

### Claude Desktop

Fügen Sie Folgendes zu Ihrer Claude-Desktop-Konfigurationsdatei (`claude_desktop_config.json`) hinzu:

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

Ersetzen Sie `https://YOUR_DOCMOST_URL.com` durch die URL Ihrer Docmost-Instanz und `YOUR_API_KEY` durch Ihren API-Schlüssel.

### Claude Code

```bash
claude mcp add Docmost --transport http https://YOUR_DOCMOST_URL.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

Oder mit `mcp-remote`:

```bash
claude mcp add docmost -- npx -y mcp-remote https://YOUR_DOCMOST_URL.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor

Fügen Sie Folgendes zu Ihrer Cursor-MCP-Konfiguration (`.cursor/mcp.json`) hinzu:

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

## Unterstützte Tools

Ihr Client kann ein Tool nur sehen und verwenden, wenn es [für Ihren Arbeitsbereich aktiviert ist](#mcp-tools-auswählen-admin) und Ihre OAuth-Anwendung oder Ihr API-Schlüssel die erforderliche Berechtigung hat.

### Seiten

| Tool | Beschreibung |
|------|-------------|
| **search_pages** | Seiten nach Stichwort durchsuchen, optional nur solche mit bestimmten Beschriftungen |
| **get_page** | Den Inhalt und die Beschriftungen einer bestimmten Seite abrufen |
| **create_page** | Eine neue Seite in einem Bereich erstellen, optional aus einer Vorlage |
| **update_page** | Titel oder Inhalt einer vorhandenen Seite aktualisieren |
| **list_pages** | Zuletzt verwendete Seiten in einem Bereich oder mit einer bestimmten Beschriftung auflisten |
| **list_child_pages** | Untergeordnete Seiten einer bestimmten Seite auflisten |
| **duplicate_page** | Eine Seite innerhalb ihres Bereichs duplizieren |
| **copy_page_to_space** | Eine Seite in einen anderen Bereich kopieren |
| **move_page** | Eine Seite an eine andere Position oder zu einem anderen übergeordneten Element verschieben |
| **move_page_to_space** | Eine Seite in einen anderen Bereich verschieben |

### Bereiche

| Tool | Beschreibung |
|------|-------------|
| **get_space** | Details eines bestimmten Bereichs abrufen |
| **list_spaces** | Alle Bereiche auflisten, auf die Sie Zugriff haben |
| **create_space** | Einen neuen Bereich erstellen |
| **update_space** | Name oder Beschreibung eines Bereichs aktualisieren |

### Kommentare

| Tool | Beschreibung |
|------|-------------|
| **get_comments** | Kommentare auf einer Seite abrufen |
| **create_comment** | Einen Kommentar zu einer Seite hinzufügen |
| **update_comment** | Einen vorhandenen Kommentar aktualisieren |

### Beschriftungen

| Tool | Beschreibung |
|------|-------------|
| **list_labels** | Die in Ihren Bereichen verwendeten Beschriftungen auflisten |
| **add_page_labels** | Beschriftungen zu einer Seite hinzufügen |
| **remove_page_labels** | Beschriftungen von einer Seite entfernen |

Zum Hinzufügen und Entfernen von [Beschriftungen](/user-guide/pages/labels) benötigen Sie Bearbeitungsrechte für die Seite. Eine Beschriftung, die es noch nicht gibt, wird beim Hinzufügen erstellt.

### Vorlagen

| Tool | Beschreibung |
|------|-------------|
| **list_templates** | Die Vorlagen auflisten, die Sie verwenden können |
| **get_template** | Den Inhalt einer Vorlage abrufen |

### Bases

| Tool | Beschreibung |
|------|-------------|
| **list_bases** | Bases nach Namen in allen Bereichen oder in einem Bereich finden |
| **get_base** | Die Eigenschaften und Ansichten einer Base abrufen |
| **list_base_rows** | Die Zeilen einer Base mit Filtern und Sortierung auflisten |
| **get_base_row** | Eine Zeile einer Base abrufen |
| **create_base** | Eine Base in einem Bereich oder unter einer Seite erstellen |
| **create_base_property** | Eine Eigenschaft zu einer Base hinzufügen |
| **update_base_property** | Eine Eigenschaft umbenennen oder ihre Auswahlmöglichkeiten und Optionen ändern |
| **create_base_rows** | Zeilen zu einer Base hinzufügen |
| **update_base_rows** | Zellen in den Zeilen einer Base ändern |
| **create_base_view** | Eine Tabellen-, Kanban-, Kalender- oder Zeitleistenansicht hinzufügen |
| **update_base_view** | Filter, Sortierung oder Layout einer Ansicht ändern |

Die Base-Tools arbeiten mit [Bases](/user-guide/bases). Tools können keine Bases, Eigenschaften, Zeilen oder Ansichten löschen. Der Typ einer Eigenschaft lässt sich nur ändern, solange keine Zeile einen Wert darin hat. Seiten-Tools ändern keine Zeilen einer Base, und Bases lassen sich über MCP noch nicht duplizieren oder in einen anderen Bereich kopieren.

### Sonstiges

| Tool | Beschreibung |
|------|-------------|
| **search_attachments** | Dateianhänge im gesamten Arbeitsbereich durchsuchen |
| **list_workspace_members** | Mitglieder des Arbeitsbereichs auflisten |
| **get_current_user** | Details des authentifizierten Benutzers abrufen |

## Berechtigungen

Ihre Berechtigungen für Bereiche und Seiten gelten weiterhin. Eine Seite, die Sie nur ansehen dürfen, kann auch ein Client mit Schreibzugriff nicht bearbeiten.

Das Deaktivieren eines Tools wirkt sich nur auf MCP aus. Deaktiviert ein Administrator beispielsweise **create_comment**, können Clients keine Kommentare mehr in Ihrem Namen veröffentlichen. Direkt in Docmost können Sie weiterhin überall dort kommentieren, wo Sie dazu berechtigt sind.
