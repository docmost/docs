---
sidebar_position: 3
---

# Arbeitsbereich
In **Docmost** dient ein **Arbeitsbereich** als primärer Container für die Organisation Ihrer Dokumentation und Ihrer Zusammenarbeit. Er umfasst alle Ihre Inhalte, Benutzerrollen und Berechtigungen. Innerhalb eines Arbeitsbereichs können Sie mehrere **Bereiche** erstellen, um Informationen zu verschiedenen Teams, Projekten oder Abteilungen zu kategorisieren und zu verwalten.

### Aufbau des Arbeitsbereichs

- **Arbeitsbereich**: Die Entität der obersten Ebene, die Ihre gesamte Dokumentation beherbergt.
- **Bereiche**: Unterteilungen innerhalb eines Arbeitsbereichs, die jeweils einem bestimmten Team, Projekt oder einer bestimmten Abteilung gewidmet sind.
- **Seiten**: Einzelne Dokumente, die sich innerhalb von Bereichen befinden.

> Diese hierarchische Struktur — `Workspace → Space → Page` — ermöglicht eine organisierte und effiziente Verwaltung von Inhalten.

### Benutzerrollen und Berechtigungen

Innerhalb eines Arbeitsbereichs können Benutzern verschiedene Rollen zugewiesen werden:

- **Owner**: Hat die volle administrative Kontrolle über den Arbeitsbereich.
- **Admin**: Kann Bereiche und Benutzer innerhalb des Arbeitsbereichs verwalten.
- **Member**: Hat Zugriff auf zugewiesene Bereiche und kann basierend auf den Berechtigungen Inhalte beitragen.

Jeder Bereich innerhalb des Arbeitsbereichs kann seine eigenen Berechtigungen definieren:

- **Vollzugriff**: Kann den Bereich verwalten, einschließlich des Hinzufügens oder Entfernens von Mitgliedern und des Bearbeitens von Inhalten.
- **Bearbeiten**: Kann Inhalte innerhalb des Bereichs ändern, aber keine Mitglieder verwalten.
- **Ansehen**: Lesezugriff auf die Inhalte des Bereichs.

### Zugriff eines Mitglieds ansehen

Arbeitsbereich-Eigentümer und -Administratoren können einsehen, auf welche Bereiche ein Mitglied Zugriff hat und welchen Gruppen es angehört. Dies ist in der Enterprise-Edition verfügbar.

1. Gehen Sie zu **Einstellungen** > **Mitglieder**.
2. Klicken Sie neben dem Mitglied auf das Menü **...**.
3. Wählen Sie **Zugriff anzeigen**.

Der Dialog hat zwei Tabs, jeweils mit einem Suchfeld:

- **Bereiche**: Alle Bereiche, auf die das Mitglied zugreifen kann, mit seiner Rolle darin (**Voller Zugriff**, **Kann bearbeiten** oder **Kann anzeigen**). Es wird angezeigt, ob das Mitglied direkt im Bereich ist oder über welche Gruppen. Archivierte Bereiche tragen das Label **Archiviert**.
- **Gruppen**: Die Gruppen, denen das Mitglied angehört, mit der Anzahl der Bereiche, die jede Gruppe gewährt, und der Anzahl ihrer Mitglieder.

Bereiche werden auch aufgelistet, wenn Sie selbst nicht Mitglied darin sind. Einschränkungen auf Seitenebene werden nicht angezeigt. Der Dialog ist schreibgeschützt.

### Integrationen {#integrations}

Arbeitsbereich-Administratoren installieren und deinstallieren Anbieter unter **Einstellungen** > **Integrationen**. Jedes Mitglied verbindet sein eigenes Konto unter **Einstellungen** > **Konto** > **Verbindungen**, um Link-Vorschauen zu sehen. Einrichtung und unterstützte Anbieter finden Sie unter [Integrationen](/self-hosting/integrations).

