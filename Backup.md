# Backup

To perform a complete backup workflow we use the following libraries:
- [pgBackrest](https://pgbackrest.org/) as a backup and restore solution for PostgreSQL
- [rclone](https://rclone.org/) to upload the backup to Google Drive
- [msmtp](https://wiki.archlinux.org/title/Msmtp) to send emails using smtp when any error occur when performing a backup or uploading a backup
- [cron](https://askubuntu.com/questions/2368/how-do-i-set-up-a-cron-job) that is a built-in shell command to schedule a job

Down bellow you will find how to config this libraries, also the config files, scripts and other files can be find on this repository.

## How to perform a backup?

### Setup

### First Scenario - Restore the entire cluster from zero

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

### 3 - Start the postgres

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

## How to upload the backup to Google Drive?

### Configuration

### Commands

## How to send emails when a error occur?

## How to schedule automatically backups?
