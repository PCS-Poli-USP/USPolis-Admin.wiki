# Backup

To perform a complete backup workflow we use the following libraries:
- [pgBackrest](https://pgbackrest.org/) as a backup and restore solution for PostgreSQL
- [rclone](https://rclone.org/) to upload the backup to Google Drive
- [msmtp](https://wiki.archlinux.org/title/Msmtp) to send emails using smtp when any error occur when performing a backup or uploading a backup
- [cron](https://askubuntu.com/questions/2368/how-do-i-set-up-a-cron-job) that is a built-in shell command to schedule a job

Down bellow you will find backup concepts, how to config this libraries, also the config files, scripts and other files can be find on this repository.

## Some important concepts

## How to perform a backup?

### Setup, config and main commands

#### History and configuration

List the backup history:
```bash
pgbackrest info
```
You will see backup labels like **20250831-205757F** were you have date-id-type. 

Type can be F - full, D - differential, I - incremental. 

Also you can see the start/stop timestamp, the database size, the database backup side, the repository backup size (the most important).

#### Validate configuration

Check if `pgbackrest.conf`, folders, permissions is correct

```bash
pgbackrest check
```

#### Backups

Full backup of the entire cluster.

```bash
pgbackrest --stanza=main backup --type=full
```
Diferential backup, copying all files since the last full backup. 

```bash
pgbackrest --stanza=main backup --type=diff
```

Incremental backup, copying all files since the last backup of any type.

```bash
pgbackrest --stanza=main backup --type=incr
```

#### Restore a backup

```bash
pgbackrest --stanza=main restore --type=default --delta --target-dir=/var/lib/postgresql/data
```

The `--delta` ignores files that not change, the `--target-dir` specifies were the restore files will be put.

To restore in a point on time (PITR) use:
```bash
pgbackrest --stanza=main restore --type=time \
  --target="2025-10-27 20:30:00" \
  --target-action=promote
```

### First Scenario - Restore the entire cluster from zero

> [!IMPORTANT]
> Here we assume that you correctly setup your backup environment and you have a main stanza

> [!IMPORTANT]
> If you want to restore to a specific backup use the flag --set=BACKUP_LABEL

> [!IMPORTANT]
> If you want to restore to a specific TIME use the following flags --type=time --target="2025-10-20  15:00:00" --target-action=promote

#### 1 - Setup the environment

First stop the postgres, rename the old cluster folder (main -> old_main) and create a new one were the backup will be set

```bash
sudo systemctl stop postgresql
sudo mv /var/lib/postgresql/16/main /var/lib/postgresql/16/old_main
sudo mkdir /var/lib/postgresql/16/main
sudo chown postgres:postgres /var/lib/postgresql/16/main
```

#### 2 - Restore with pgBackRest
```bash
sudo -u postgres pgbackrest --stanza=main restore \
  --delta \
  --log-level-console=info
```

#### 3 - Start the postgres

Run this command:
```bash
sudo systemctl start postgresql
```

If everything is okay, the cluster is now running with backup data and you can delete the old_main folder:
```bash
sudo systemctl stop postgresql
sudo rm -rf /var/lib/postgresql/16/main
sudo systemctl start postgresql
```

If anything wrong happens you have the old_main folder to restore
what you have done, just do:

```bash
sudo systemctl stop postgresql
sudo rm -rf /var/lib/postgresql/16/main
sudo mv /var/lib/postgresql/16/old_main /var/lib/postgresql/16/main
sudo chown postgres:postgres /var/lib/postgresql/16/main
sudo systemctl start postgresql
```

### Second Scenario - Restore only a specific data base and not the entire cluster

The pgBackRest haven't a command to restore only a db, so the way to do that is:

#### 1 - Restore the entire cluster on a temporary folder

The following command will restore the cluster on a temporary folder (restore_temp):

```bash
sudo -u postgres pgbackrest --stanza=main restore \
  --delta \
  --db-path=/var/lib/postgresql/restore_temp \
  --log-level-console=info
```

Fix the permissions:
```bash
sudo chown -R postgres:postgres /var/lib/postgresql/restore_data
```

#### 2 - Start a PostgreSQL instance pointing to this folder

```bash
sudo -u postgres /usr/lib/postgresql/16/bin/pg_ctl start \
  -D /var/lib/postgresql/restore_temp -o "-p 5433" \
  -l /tmp/database_restore.log
```

#### 3 - Export the database with `pg_dump`

Connect to the new instance and export the database:

```bash
pg_dump --clean --create -h localhost -p 5433 -U postgres database_name > /tmp/database_dump.sql
```
*Use the port created on step 2, default is 5432 but you have already a instance running on it*

The `--clean`and `--create` flags are for drop the database and create database respectively.

#### 4 - Import the database to the main instance

Now we must run the dump:

```bash
psql -U postgres -d database_name -f /tmp/database_dump.sql
``

Now we must stop and remove the temporary cluster:
```bash
sudo -u postgres pg_ctl -D /var/lib/postgresql/restore_temp stop
sudo rm -rf /var/lib/postgresql/restore_temp
```


## How to upload the backup to Google Drive?

### Configuration

### Commands

## How to send emails when a error occur?

## How to schedule automatically backups?
