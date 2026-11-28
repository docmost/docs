---
sidebar_position: 4
---

# Bereiche

Docmost-**Bereiche** sind dedizierte, organisierte Areale innerhalb Ihres Arbeitsbereichs, die Dokumente, Berechtigungen und Mitarbeiter nach Projekt, Team oder Zweck gruppieren.

Bereiche fungieren als Ordner der obersten Ebene. Innerhalb eines Bereichs können Sie:
- Seiten zwischen Bereichen verschieben oder kopieren
- Verschachtelte Seitenhierarchien erstellen
- Seiten in der Seitenleiste per Drag-and-Drop verschieben
- Seiten importieren oder exportieren

### Einen Bereich erstellen
So erstellen Sie einen neuen Bereich:

1. Gehen Sie zu **Einstellungen > Bereiche**.
2. Klicken Sie oben rechts auf die Schaltfläche **Bereich erstellen**.
3. Im Popup:
    - Geben Sie einen **Bereichsname** ein (z. B. `Engineering`).
    - Wählen Sie einen benutzerdefinierten **Bereichs-Slug**.
    - Fügen Sie eine optionale **Beschreibung** hinzu.
4. Klicken Sie auf **Erstellen**, um den Vorgang abzuschließen.
5. Sie werden zu dem neu erstellten Bereich weitergeleitet.

> Als Ersteller werden Sie zum **Bereichsadministrator** mit **Vollzugriff**-Berechtigungen.

### Mitglieder zu einem Bereich hinzufügen

So fügen Sie Mitglieder zu einem Bereich hinzu:

1. Klicken Sie in der Seitenleiste auf **Bereichseinstellungen** für den Bereich, den Sie verwalten möchten.
2. Gehen Sie im Popup zum Tab **Mitglieder**.
3. Klicken Sie auf **Bereichsmitglieder hinzufügen**.
4. Suchen Sie nach einzelnen Arbeitsbereichsmitgliedern oder Gruppen.
5. Wählen Sie eine Rolle aus und klicken Sie auf **Hinzufügen**.

Die verfügbaren Bereichsrollen sind:
- **Vollzugriff:** Volle Kontrolle über Einstellungen, Berechtigungen und Seiten.
- **Bearbeiten:** Kann Seiten innerhalb des Bereichs erstellen und ändern.
- **Betrachter:** Kann Seiten ansehen, aber nicht bearbeiten.

### Ein Mitglied aus einem Bereich entfernen

So entfernen Sie ein Mitglied oder eine Gruppe aus einem Bereich:

1. Klicken Sie in der Seitenleiste auf **Bereichseinstellungen** für den Bereich, den Sie verwalten möchten.
2. Gehen Sie im Popup zum Tab **Mitglieder**.
3. Klicken Sie auf die **drei Punkte (⋯)** neben dem Mitglied oder der Gruppe.
4. Wählen Sie **Bereichsmitglied entfernen**.
5. Klicken Sie zur Bestätigung auf **Entfernen**.

Entfernte Mitglieder verlieren den Zugriff auf den Bereich, es sei denn, sie gehören noch einer Gruppe an, die Mitglied des Bereichs ist. Ein Bereich muss mindestens ein Mitglied mit **Vollzugriff** behalten.

### Einen Bereich bearbeiten

So aktualisieren Sie die Details eines Bereichs:

1. Gehen Sie zu **Einstellungen > Bereiche**.
2. Wählen Sie den Bereich aus.
3. Wechseln Sie im Popup zum Tab **Einstellungen**.
4. Bearbeiten Sie den **Namen**, den **Slug** oder die **Beschreibung**.
5. Klicken Sie auf **Speichern**, um die Änderungen zu übernehmen.

### Einen Bereich exportieren

Sie können Seiten und Anhänge innerhalb eines Bereichs für die Sicherung, Migration oder Offline-Nutzung exportieren. Docmost bietet sowohl Markdown- als auch HTML-Exportformate.

  <p align="center">
<img src="/docs/img/space-settings.png" width="500"/>
</p>

So exportieren Sie einen Bereich:

1. Navigieren Sie zu den **Bereichseinstellungen**.

2. Wählen Sie innerhalb der **Bereichseinstellungen** oben den Tab **Einstellungen** aus.

3. Klicken Sie auf die Schaltfläche **Exportieren**, um den Exportvorgang zu starten.

  <p align="center">
<img src="/docs/img/export-space.png" width="500"/>
</p>

4. Im Export-Dialog:
   - Wählen Sie Ihr gewünschtes Exportformat: **Markdown** oder **HTML**.
   - Aktivieren Sie die Option **Anhänge einbeziehen**, wenn Sie angehängte Dateien zusammen mit Ihren Inhalten exportieren möchten.

5. Klicken Sie auf die Schaltfläche **Exportieren**, um den Download zu starten.

Die exportierten Inhalte werden in einer ZIP-Datei gebündelt und automatisch auf Ihr Gerät heruntergeladen. Anschließend können Sie sie nach Ihren Bedürfnissen extrahieren und verwenden.

### Einen Bereich archivieren {#archiving-a-space}

Archivieren Sie einen Bereich, den Sie nicht mehr nutzen, damit er aus Bereichslisten und der Suche verschwindet, ohne ihn zu löschen. Personen mit **Vollzugriff** auf einen Bereich können ihn archivieren und wiederherstellen.

So archivieren Sie einen Bereich:

1. Öffnen Sie die **Einstellungen** des Bereichs.
2. Wechseln Sie zum Tab **Einstellungen**.
3. Klicken Sie neben **Bereich archivieren** auf **Archivieren**.
4. Klicken Sie zur Bestätigung auf **Archivieren**.

Wenn ein Bereich archiviert ist:

- Er wird in Bereichslisten ausgeblendet. Um ihn zu sehen, wählen Sie auf der Seite **Bereiche** oder unter **Einstellungen > Bereiche** im Filter neben dem Suchfeld **Archivierte Bereiche**.
- Die Suche lässt seine Seiten aus, solange Sie [Archivierte einschließen](/user-guide/search#archived-spaces) nicht aktivieren. Archivierte Bereiche werden nie für AI Answers verwendet.
- Mitglieder behalten ihre Rollen und können seine Seiten weiterhin öffnen und bearbeiten. Der Bereich zeigt einen Hinweis, dass er archiviert ist.
- Öffentliche Links zu seinen Seiten funktionieren weiter.

Um den Bereich wiederherzustellen, klicken Sie im Hinweis auf **Bereich wiederherstellen** oder im Tab **Einstellungen** des Bereichs auf **Wiederherstellen**.

Persönliche Bereiche können nicht archiviert werden.

### Einen Bereich löschen

Wenn Sie einen Bereich löschen, wird er in den Papierkorb verschoben. Seine Mitglieder verlieren sofort den Zugriff.

So löschen Sie einen Bereich:

1. Öffnen Sie die **Einstellungen** des Bereichs.
2. Wechseln Sie zum Tab **Einstellungen**.
3. Klicken Sie auf die Schaltfläche **Löschen**.
4. Klicken Sie im Bestätigungsdialog auf **In den Papierkorb verschieben**.

Eigentümer und Administratoren des Arbeitsbereichs finden gelöschte Bereiche unter **Einstellungen** > **Bereiche**. Wählen Sie im Filter neben dem Suchfeld **Papierkorb**.

Um einen Bereich wiederherzustellen, öffnen Sie im Papierkorb das Aktionsmenü in der Zeile des Bereichs und klicken Sie auf **Wiederherstellen**. Der Bereich kommt genau so zurück, wie er war, mit seinen Mitgliedern, Berechtigungen, Freigabelinks, seinem Veröffentlichungsstatus und seinen Einstellungen.

Nur Eigentümer des Arbeitsbereichs können einen Bereich dauerhaft löschen. Öffnen Sie im Papierkorb das Aktionsmenü in der Zeile des Bereichs, klicken Sie auf **Endgültig löschen** und geben Sie zur Bestätigung den Bereichsnamen ein.

> ⚠️ Beim dauerhaften Löschen eines Bereichs werden alle seine Seiten, Kommentare und Anhänge entfernt. Das lässt sich nicht rückgängig machen.

Bereiche, die im Papierkorb bleiben, werden nach der **Aufbewahrungsdauer des Papierkorbs** des Arbeitsbereichs dauerhaft gelöscht. Standardmäßig sind das 30 Tage. In der Enterprise-Edition können Sie die Frist unter **Einstellungen** > [**Security & SSO**](/user-guide/security#trash-retention) ändern.

Ein Bereich im Papierkorb behält seinen URL-Slug, bis er dauerhaft gelöscht wird. Sie können diesen Slug in der Zwischenzeit nicht für einen neuen Bereich verwenden. Solange Ihr persönlicher Bereich im Papierkorb liegt, können Sie keinen neuen persönlichen Bereich erstellen.
