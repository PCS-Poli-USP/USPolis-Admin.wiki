# Backup

To perform a complete backup workflow we use the following libraries:
- [pgBackrest](https://pgbackrest.org/) as a backup and restore solution for PostgreSQL
- [rclone](https://rclone.org/) to upload the backup to Google Drive
- [msmtp](https://wiki.archlinux.org/title/Msmtp) to send emails using smtp when any error occur when performing a backup or uploading a backup
- [cron](https://askubuntu.com/questions/2368/how-do-i-set-up-a-cron-job) that is a built-in shell command to schedule a job

Down bellow you will find how to config this libraries, also the config files, scripts and other files can be find on this repository.

## How to perform a backup?

### Configuration

### Commands

## How to upload the backup to Google Drive?

### Configuration

### Commands

## How to send emails when a error occur?

## How to schedule automatically backups?
