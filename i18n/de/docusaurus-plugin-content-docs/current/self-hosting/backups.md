---
sidebar_position: 6
---

# Backup und Wiederherstellung

Docmost speichert Arbeitsbereichsdaten in PostgreSQL und hochgeladene Dateien auf dem Datenträger oder in einem Objektspeicher. Dieser Leitfaden beschreibt Backup und Wiederherstellung für Docker-Compose- und Nicht-Docker-Installationen.

## Was zu sichern ist {#what-to-back-up}

| Daten | Zu sichern |
| --- | --- |
| PostgreSQL | Ein Datenbank-Dump mit Seiten, Benutzern, Einstellungen und anderen Arbeitsbereichsdaten. |
| Hochgeladene Dateien | Das lokale Speicherverzeichnis oder Ihr S3-Bucket bzw. Azure-Blob-Container. |
| Konfiguration | `docker-compose.yml`, alle `.env`-Dateien und weitere Bereitstellungskonfigurationen. |

Notieren Sie zu jedem Backup die Docmost- und die PostgreSQL-Version. Bewahren Sie den ursprünglichen Wert von `APP_SECRET` auf; er wird nach einer Wiederherstellung benötigt, um MFA-Secrets, Integrations-Tokens und SIEM-Zugangsdaten zu entschlüsseln.

Schützen Sie Backups vor unbefugtem Zugriff und speichern Sie eine Kopie außerhalb des Docmost-Servers. Wenn Sie S3, Azure Blob Storage oder ClickHouse verwenden, sichern Sie diese Dienste separat. Dieser Leitfaden behandelt keine Redis-Warteschlangen.

## Backup {#backup}

Die folgenden Befehle können ausgeführt werden, während Docmost online ist. [`pg_dump`](https://www.postgresql.org/docs/current/backup-dump.html) erstellt einen konsistenten Snapshot der Datenbank, ohne die normale Nutzung zu blockieren.

Hochgeladene Dateien werden separat kopiert. Dateien, die während des Backups geändert oder gelöscht werden, stimmen möglicherweise nicht mit dem Datenbank-Snapshot überein. Um dies zu vermeiden, stoppen Sie alle Docmost-Instanzen, bis beide Backups abgeschlossen sind. Lassen Sie PostgreSQL weiterlaufen.

Erstellen Sie ein Backup-Verzeichnis außerhalb des Verzeichnisses mit den hochgeladenen Dateien:

```shell
umask 077
backup_dir="$(pwd)/backups/docmost-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$backup_dir"
```

### Docker Compose {#docker-compose}

Führen Sie diese Befehle im Verzeichnis aus, das `docker-compose.yml` enthält.

Die Docker-Beispiele verwenden die Compose-Dienstnamen `docmost`, `db` und `redis` aus dem [Installationsleitfaden](/installation). Passen Sie sie an, falls Ihre Namen abweichen. Ersetzen Sie vor dem Ausführen der Befehle `<database_user>` durch Ihren `POSTGRES_USER`-Wert und `<database_name>` durch Ihren `POSTGRES_DB`-Wert.

Um Docmost während des Backups anzuhalten, führen Sie zuerst `docker compose stop docmost` aus.

Sichern Sie die Datenbank:

```shell
docker compose exec -T db pg_dump -U <database_user> -d <database_name> -Fc > "$backup_dir/docmost-database.dump"
```

Wenn Sie den lokalen Speichertreiber verwenden, sichern Sie das Upload-Volume:

```shell
docker compose cp docmost:/app/data/storage/. - > "$backup_dir/docmost-storage.tar"
test -s "$backup_dir/docmost-storage.tar"
```

`test -s` wird mit einem Fehler beendet, wenn das Archiv leer ist. Das bedeutet, dass der Kopiervorgang fehlgeschlagen ist.

Kopieren Sie Ihre Compose-Datei:

```shell
cp docker-compose.yml "$backup_dir/"
```

Kopieren Sie alle `.env`-Dateien in dasselbe Backup-Verzeichnis. Wenn Sie Docmost gestoppt haben, starten Sie es mit `docker compose start docmost` wieder.

### PostgreSQL ohne Docker {#postgresql-without-docker}

Verwenden Sie `pg_dump` aus derselben PostgreSQL-Hauptversion wie Ihr Server. Ersetzen Sie `<database_user>` und `<database_name>` durch Ihren PostgreSQL-Benutzer und den Namen Ihrer Datenbank. Ändern Sie `localhost`, wenn Ihre Datenbank auf einem anderen Host läuft.

```shell
pg_dump -h localhost -U <database_user> -d <database_name> -Fc -f "$backup_dir/docmost-database.dump"
```

### Lokaler Speicher ohne Docker-Volume {#local-storage-without-a-docker-volume}

Wenn Sie den lokalen Speichertreiber verwenden, werden hochgeladene Dateien unter `data/storage` im Docmost-Projektverzeichnis gespeichert. Ersetzen Sie `/opt/docmost/data/storage` durch den Pfad Ihrer Installation.

```shell
tar -czf "$backup_dir/docmost-storage.tar.gz" -C /opt/docmost/data/storage .
```

Kopieren Sie Ihre Konfigurationsdateien in das Backup-Verzeichnis. Wenn Sie Docmost gestoppt haben, starten Sie es über Ihren Prozessmanager neu, nachdem sowohl die Datenbank als auch die Dateien gesichert wurden.

## Wiederherstellung {#restore}

Stellen Sie die Datenbank und die Dateien aus demselben Backup wieder her. Verwenden Sie den ursprünglichen Wert von `APP_SECRET`, dieselbe Docmost-Version und dieselbe PostgreSQL-Hauptversion. Wenn Sie eine Aktualisierung planen, führen Sie sie nach der Wiederherstellung durch.

Auf dem PostgreSQL-Server müssen die Erweiterungen `unaccent` und `pg_trgm` verfügbar sein, bei Verwendung von pgvector zusätzlich `vector`. Der Benutzer für die Wiederherstellung muss berechtigt sein, diese Erweiterungen neu zu erstellen.

Die folgenden [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html)-Befehle überschreiben vorhandene Docmost-Daten. Erstellen Sie zuerst ein Backup der Zielinstanz und lassen Sie alle Docmost-Instanzen gestoppt, bis die Datenbank und die Dateien wiederhergestellt sind.

Legen Sie den Pfad zu Ihrem Backup-Verzeichnis fest:

```shell
backup_dir="/path/to/backups/docmost-20261029-120000"
```

### Docker Compose {#docker-compose-1}

Stellen Sie Ihre Compose-Konfiguration und Ihre `.env`-Dateien wieder her. Setzen Sie den Image-Tag von Docmost auf die gesicherte Version, auch wenn Sie zuvor `latest` verwendet haben.

Führen Sie diese Befehle im Verzeichnis aus, das `docker-compose.yml` enthält. Verwenden Sie Ihre Compose-Dienstnamen und ersetzen Sie `<database_user>` durch `POSTGRES_USER` und `<database_name>` durch `POSTGRES_DB` aus Ihrer wiederhergestellten Konfiguration:

```shell
docker compose stop docmost
docker compose up -d db redis
docker compose exec -T db pg_isready -U <database_user> -d <database_name>
```

Warten Sie, bis PostgreSQL meldet, dass Verbindungen angenommen werden, und stellen Sie dann die Datenbank wieder her:

```shell
docker compose exec -T db pg_restore -U <database_user> -d <database_name> \
  --clean --if-exists --no-owner --no-privileges --single-transaction \
  < "$backup_dir/docmost-database.dump"
```

Wenn Sie den lokalen Speichertreiber verwenden, stellen Sie das Upload-Volume wieder her:

```shell
docker compose create docmost
docker compose cp --archive - docmost:/app/data/storage < "$backup_dir/docmost-storage.tar"
```

`docker compose create` bereitet den Container vor, ohne Docmost zu starten. Das ist auf einem neuen Server nötig, bevor Dateien hineinkopiert werden können.

Backups, die mit der vorherigen Version dieses Leitfadens erstellt wurden, heißen `docmost-storage.tar.gz`. Stellen Sie diese mit demselben `docker compose cp`-Befehl wieder her und verwenden Sie dabei diesen Dateinamen.

Sobald die Datenbank und die Dateien wiederhergestellt sind, starten Sie Docmost:

```shell
docker compose up -d docmost
```

### PostgreSQL ohne Docker {#postgresql-without-docker-1}

Erstellen Sie auf einem neuen PostgreSQL-Server zuerst die Datenbank und ihren Benutzer. Verwenden Sie `pg_restore` aus derselben PostgreSQL-Hauptversion, mit der das Backup erstellt wurde. Führen Sie die Wiederherstellung mit dem Benutzer aus, dem die Docmost-Datenbank und ihre Objekte gehören:

```shell
pg_restore -h localhost -U <database_user> -d <database_name> \
  --clean --if-exists --no-owner --no-privileges --single-transaction \
  "$backup_dir/docmost-database.dump"
```

### Lokaler Speicher ohne Docker-Volume {#local-storage-without-a-docker-volume-1}

Ersetzen Sie `/opt/docmost/data/storage` durch Ihren lokalen Speicherpfad. Führen Sie diese Befehle mit dem Betriebssystembenutzer aus, unter dem Docmost läuft, damit die Dateien beschreibbar bleiben:

```shell
mkdir -p /opt/docmost/data/storage
tar -xzf "$backup_dir/docmost-storage.tar.gz" -C /opt/docmost/data/storage
```

Stellen Sie Ihre Konfiguration wieder her und starten Sie Docmost anschließend neu.
