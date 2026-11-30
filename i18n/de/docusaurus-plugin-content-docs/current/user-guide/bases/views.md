---
sidebar_position: 2
tags:
  - enterprise
---

# Ansichten

Eine Ansicht ist eine gespeicherte Art, die Zeilen in einer Base zu betrachten. Jede Ansicht merkt sich ihre eigenen Filter, Sortierungen, sichtbaren Eigenschaften, das Spaltenlayout und die Gruppierung, sodass Sie eine Tabelle zum Bearbeiten und ein Board zum Verfolgen derselben Datensätze behalten können. Ansichten erscheinen als Registerkarten über der Base. Klicken Sie auf eine Registerkarte, um zu ihr zu wechseln.

Eine Base unterstützt vier Ansichtstypen: **Tabelle**, **Kanban**, **Kalender** und **Zeitleiste**.

## Tabellenansicht

Die Tabellenansicht ist ein Raster aus Zeilen und Spalten. Sie ist die Standardansicht, wenn Sie eine Base erstellen.

- Eine Zeile hinzufügen — verwenden Sie das Steuerelement zum Hinzufügen von Zeilen am unteren Rand des Rasters. Die erste bearbeitbare Zelle wird fokussiert, sodass Sie mit der Eingabe beginnen können.
- Eine Zelle bearbeiten — klicken Sie hinein. Jeder Eigenschaftstyp hat seinen eigenen Editor: ein Textfeld, eine Zahleneingabe, ein Dropdown für Auswahl und Status, eine Auswahl für Person und Seite, eine Datumsauswahl, einen Kontrollkästchen-Umschalter und so weiter.
- Zeilen neu anordnen — ziehen Sie eine Zeile an ihrer Zeilennummer auf der linken Seite.
- Zeilen auswählen — verwenden Sie das Kontrollkästchen an der Zeilennummer. Wählen Sie mehrere aus, um gemeinsam mit ihnen zu arbeiten.
- Zeilen löschen — wählen Sie eine oder mehrere Zeilen aus und löschen Sie sie über die Auswahlleiste.
- Eine Zeile erweitern — öffnen Sie eine Zeile als Datensatz, um jede Eigenschaft auf einmal zu sehen und zu bearbeiten (siehe unten).
- Spalten ausblenden oder anzeigen — verwenden Sie das Eigenschaften-Steuerelement in der Symbolleiste, um auszuwählen, welche Eigenschaften sichtbar sind.
- Spalten neu anordnen und Größe ändern — ziehen Sie Spaltenüberschriften und ihre Größengriffe. Siehe [Eigenschaften](./properties.md).

## Kanban-Ansicht

Die Kanban-Ansicht ist ein Board aus Karten, die in Spalten gruppiert sind.

- Das Board wird nach einer **Auswahl**- oder **Status**-Eigenschaft gruppiert. Jede Option wird zu einer Spalte, und Zeilen ohne Wert werden in einer Spalte **Kein Wert** gesammelt.
- Verschieben Sie eine Karte zwischen Spalten, um ihren Wert für die Gruppierungseigenschaft zu ändern.
- Ordnen Sie Karten innerhalb einer Spalte neu an, indem Sie sie ziehen.
- Ordnen Sie Spalten neu an oder blenden Sie sie aus, um sich auf die wichtigen Phasen zu konzentrieren.
- **Karteneigenschaften** — wählen Sie aus, welche Eigenschaften zusätzlich zum Titel auf jeder Karte erscheinen.

Um ein Board zu gruppieren, benötigt die Base mindestens eine Auswahl- oder Status-Eigenschaft.

## Kalenderansicht {#calendar-view}

Die Kalenderansicht zeigt Zeilen in einem Kalender, angeordnet nach einer Datumseigenschaft. Zeilen ohne Datum erscheinen nicht im Kalender.

Wählen Sie in den Kalendereinstellungen (Zahnradsymbol) unter **Kalender nach** die Eigenschaft aus. Das kann eine Eigenschaft vom Typ **Datum**, **Erstellt am** oder **Zuletzt bearbeitet am** sein. Hat die Base keine, klicken Sie auf **Datumseigenschaft erstellen**. Ein Datum mit Enddatum erstreckt sich über mehrere Tage, und ein Datum mit Uhrzeit erscheint in der Wochenansicht zu dieser Uhrzeit.

- Wechseln Sie zwischen **Monat** und **Woche** und bewegen Sie sich mit **Heute** und den Pfeilen durch die Zeit. Auf kleinen Bildschirmen ist nur die Monatsansicht verfügbar.
- Jede Zeile zeigt ihren Titel. Weitere Eigenschaften wählen Sie unter **Karteneigenschaften**. In der Monatsansicht erscheinen sie, wenn Sie mit der Maus über eine Zeile fahren.
- Hat ein Tag mehr Zeilen, als Platz ist, klicken Sie auf **+N weitere**, um den Rest zu sehen.
- Um Samstage und Sonntage auszublenden, schalten Sie in den Kalendereinstellungen **Wochenenden anzeigen** aus.

Wenn Sie die Base bearbeiten können:

- Doppelklicken Sie auf einen Tag oder in der Wochenansicht auf ein Zeitfenster, um eine Zeile mit diesem Datum hinzuzufügen. Ziehen Sie über mehrere Tage oder Zeitfenster, um eine Zeile mit einem Zeitraum hinzuzufügen.
- Ziehen Sie eine Zeile auf einen anderen Tag, um ihr Datum zu ändern. In der Wochenansicht ändert das Ziehen auch die Uhrzeit.
- Ziehen Sie am Rand einer Zeile, um ihren Beginn oder ihr Ende zu ändern.
- Änderungen an **Monat** oder **Woche**, **Kalender nach**, **Wochenenden anzeigen** und **Karteneigenschaften** werden für alle gespeichert.

Ziehen funktioniert nur mit einer Eigenschaft vom Typ **Datum**, da **Erstellt am** und **Zuletzt bearbeitet am** automatisch ausgefüllt werden. Klicken Sie auf eine Zeile, um sie zu öffnen.

Sie können einen Kalender wie jede andere Ansicht filtern. Zeilen sind nach Datum sortiert. Uhrzeiten erscheinen in Ihrer eigenen Zeitzone, und Daten ohne Uhrzeit stehen für alle am selben Tag.

## Zeitleistenansicht {#timeline-view}

Die Zeitleistenansicht ordnet Zeilen entlang der Zeit an. Jede Zeile hat eine eigene Linie, und ein Balken zeigt, wann sie beginnt und endet. So planen Sie Projekte, Starts und Zeitpläne.

Wählen Sie in den Zeitleisteneinstellungen (Zahnradsymbol) unter **Zeitleiste nach** die Eigenschaft aus. Das kann eine Eigenschaft vom Typ **Datum**, **Erstellt am** oder **Zuletzt bearbeitet am** sein. Ein Datum mit Enddatum bestimmt die Länge des Balkens. Um Beginn und Ende in zwei Eigenschaften zu führen, schalten Sie **Separates Enddatum** ein und wählen die Eigenschaft unter **Enddatum**. Hat die Base keine Datumseigenschaft, klicken Sie auf **Datumseigenschaft erstellen**.

- Wählen Sie im Menü neben **Heute** einen Zoom: **Stunden**, **Tag**, **Woche**, **2 Wochen**, **Monat**, **Quartal**, **Jahr** oder **5 Jahre**. Mit **Heute** und den Pfeilen bewegen Sie sich durch die Zeit, oder Sie scrollen seitwärts.
- Die Tabelle links listet alle Zeilen auf, auch Zeilen ohne Datum. Blenden Sie sie mit den Pfeilen oben ein oder aus, ziehen Sie ihren Rand, um die Breite zu ändern, und wählen Sie ihre Spalten unter **Tabelleneigenschaften**. Auf kleinen Bildschirmen ist die Tabelle zunächst ausgeblendet.
- Jeder Balken zeigt den Titel der Zeile. Weitere Eigenschaften für die Balken wählen Sie unter **Balkeneigenschaften**.
- Liegt ein Balken außerhalb der sichtbaren Daten, erscheint am Rand seiner Linie ein Pfeil. Klicken Sie darauf, um zum Balken zu springen.
- Fahren Sie mit der Maus über einen Balken, um Beginn und Ende über der Zeitleiste zu sehen.

Wenn Sie die Base bearbeiten können:

- Ziehen Sie einen Balken, um ihn zu verschieben. Ziehen Sie seinen linken oder rechten Rand, um Beginn oder Ende zu ändern.
- Klicken Sie auf die Linie einer Zeile ohne Datum, um ihr ein Datum zu geben, oder ziehen Sie für einen Zeitraum.
- Klicken Sie unten auf **Neu**, um eine Zeile hinzuzufügen. Klicken oder ziehen Sie auf dieser Linie, um eine Zeile mit Datum hinzuzufügen.
- Änderungen am Zoom, an **Zeitleiste nach**, an der Tabelle und an den **Balkeneigenschaften** werden für alle gespeichert.

Ziehen funktioniert nur mit Eigenschaften vom Typ **Datum**, weil **Erstellt am** und **Zuletzt bearbeitet am** automatisch ausgefüllt werden. Klicken Sie auf einen Balken, um seine Zeile zu öffnen.

Sie können eine Zeitleiste wie eine Tabelle sortieren und filtern. Uhrzeiten erscheinen in Ihrer eigenen Zeitzone, und Daten ohne Uhrzeit stehen für alle am selben Tag.

### Abhängigkeiten {#dependencies}

Mit Abhängigkeiten legen Sie fest, dass eine Aufgabe erst beginnen kann, wenn eine andere endet. Die Zeitleiste zeichnet einen Pfeil vom Ende der blockierenden Aufgabe zum Beginn der Aufgabe, die darauf wartet.

Zum Einschalten fahren Sie mit der Maus über einen Aufgabenbalken. Klicken Sie auf einen der Punkte an den Enden des Balkens oder beginnen Sie, den Punkt zu ziehen. Aktivieren Sie **Abhängigkeiten** im Menü, das sich neben dem Balken öffnet. Diese Einstellung finden Sie auch über das Zahnradsymbol in der Symbolleiste der Zeitleiste.

Hat die Base keine Relation auf sich selbst, legt Docmost zwei an, **Blockiert durch** und **Blockiert andere**. Hat die Base bereits eine, wählen Sie, welche Relation **Wartet auf** bedeutet. Nur Personen, die die Base bearbeiten können, können Abhängigkeiten einschalten oder diese Einstellungen ändern.

- Ein Pfeil wird rot, wenn die wartende Aufgabe beginnt, bevor ihre blockierende Aufgabe endet, oder wenn Aufgaben in einer Schleife aufeinander warten.
- Ist die andere Aufgabe noch nicht geladen, durch einen Filter ausgeblendet oder ohne Datum, erscheint der Pfeil als kurzer Stummel, der diese Aufgabe benennt. Stummel werden zu vollständigen Pfeilen, sobald Sie die andere Aufgabe durch Scrollen ins Bild holen.
- Personen, die die Base nur ansehen dürfen, sehen die Pfeile, können sie aber nicht ändern.

Wenn Sie die Base bearbeiten können:

- Fahren Sie mit der Maus über einen Balken, um an jedem Ende einen Punkt zu sehen. Ziehen Sie vom Endpunkt auf einen anderen Balken, damit die andere Aufgabe auf die aktuelle wartet. Ziehen Sie vom Startpunkt auf einen anderen Balken, damit die aktuelle Aufgabe auf die andere wartet. Das Verknüpfen verschiebt nie eine Aufgabe.
- Klicken oder tippen Sie auf eine Abhängigkeitslinie. An der Pfeilspitze neben der wartenden Aufgabe erscheint ein rotes **×**. Wählen Sie es aus, um diese Abhängigkeit zu entfernen.

Unter **Wenn eine Aufgabe verschoben wird** legen Sie fest, was mit wartenden Aufgaben passiert, wenn Sie einen Balken ziehen:

- **Wartende Aufgaben nur verschieben, wenn sie sich überschneiden würden**: Eine wartende Aufgabe wird nach hinten verschoben, und zwar nur so weit, dass sie nach dem Ende ihrer blockierenden Aufgabe beginnt. Nichts wird nach vorn verschoben. Ziehen Sie nur den Anfang eines Balkens, wird nichts anderes verschoben. Das ist die Standardeinstellung.
- **Wartende Aufgaben um denselben Betrag verschieben**: Wartende Aufgaben behalten ihren Abstand und werden um denselben Betrag verschoben, nach vorn oder nach hinten.
- **Wartende Aufgaben nicht verschieben**: Wartende Aufgaben bleiben, wo sie sind.

Nur das Ziehen in der Zeitleiste verschiebt wartende Aufgaben. Das Ändern von Daten in der Tabelle, in einem Datensatz oder anderswo tut das nicht. Wartende Aufgaben, die durch einen Filter ausgeblendet oder noch nicht geladen sind, werden ebenfalls verschoben.

Nach einem Ziehen, das andere Aufgaben verschoben hat, zeigt eine Meldung, wie viele verschoben wurden, und bietet einige Sekunden lang **Rückgängig** an. Sie schließt sich auch, wenn Sie in dieser Ansicht erneut einen Balken ziehen oder eine Abhängigkeit hinzufügen oder entfernen, die Ansicht wechseln oder die Seite verlassen. **Rückgängig** stellt die Daten aller Aufgaben wieder her, die dieses Ziehen verschoben hat, außer bei Aufgaben, die seitdem geändert wurden. Diese behalten ihre neuen Daten. Nur die Person, die gezogen hat, sieht die Meldung.

Würde das Ziehen Aufgaben verschieben, die in einer Schleife aufeinander warten, wird nur die gezogene Aufgabe verschoben. Eine sehr große Verschiebung wird abgelehnt, und nichts ändert sich.

## Ansichten erstellen und verwalten

1. Klicken Sie auf **+** neben den Ansichts-Registerkarten.
2. Wählen Sie **Tabelle**, **Kanban**, **Kalender** oder **Zeitleiste**.
3. Wählen Sie für eine Kanban-Ansicht die Auswahl- oder Status-Eigenschaft, nach der gruppiert werden soll. Wenn die Base genau eine solche Eigenschaft hat, wird sie automatisch verwendet.
4. Wählen Sie für eine Kalender- oder Zeitleistenansicht die Datumseigenschaft. Wenn die Base genau eine Eigenschaft vom Typ **Datum** hat, wird sie automatisch verwendet.

Um eine Ansicht umzubenennen, neu anzuordnen oder zu löschen, verwenden Sie ihre Registerkarte.

## Der Zeilendatensatz

Beim Erweitern einer Zeile wird diese als Datensatz in einem Dialog geöffnet, der jede Eigenschaft für diese Zeile auflistet. Aus dem Datensatz heraus können Sie:

- Jede Eigenschaft bearbeiten.
- Eine neue Eigenschaft zur Base hinzufügen.
- Zur vorherigen oder nächsten Zeile wechseln.
- Die Zeile löschen.

## Export nach CSV

Verwenden Sie das Export-Steuerelement in der Symbolleiste, um die Base als CSV-Datei herunterzuladen. Der Export umfasst die Zeilen und die sichtbaren Spalten.

## Eine Inline-Base im Vollbild öffnen

Eine in ein Dokument eingebettete Base verfügt über ein Erweiterungssteuerelement in ihrer Symbolleiste, das sie als ganze Seite öffnet und Ihnen das vollständige Raster zum Arbeiten bietet. Schließen Sie es, um zum Dokument zurückzukehren.
