# Backups & Journaling

A hands-on exploration of data protection strategies, covering creating and scheduling a cloud backup using the free tier of iDrive and enabling real-time journaling through iDrive's Continuous Data Protection feature to protect files between scheduled backups.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/2ad12a11-4f13-4f31-88f4-529153500a6b" />

## Lab Activities

### Managing Risk Through Copying Data — Backups
Created a free iDrive account at www.idrive.com without a credit card. Installed the
iDrive desktop application and completed the following steps:

- Selected folders (Documents and Pictures) for cloud backup
- Ran an initial backup and reviewed the backup log
- Configured a scheduled backup with the following options:

| Setting | Configuration |
|---------|--------------|
| Backup Type | Cloud (iDrive Free — 10 GB) |
| Schedule | Specific days and start time |
| Email Notification | Enabled |
| Missed Backup Recovery | Enabled on next startup |
| Encryption | Default encryption key |

### Managing Risk Through Copying Data — Journaling
Explored iDrive's real-time data protection features to supplement scheduled backups.

Steps performed:
- Enabled Cloud Drive Sync and located the Cloud-Drive folder in File Explorer
- Created a Test folder inside a previously selected backup folder
- Created a Word document named Replicate1.docx inside the Test folder
- Renamed the file to Replicate2.docx
- Navigated to iDrive Backup > Change and verified the renamed file appeared almost
  instantly, confirming real-time journaling was working

Continuous Data Protection settings reviewed:

| Setting | Value |
|---------|-------|
| Continuous Data Protection | On |
| Frequency | Real-time |

## Key Takeaways

- Scheduled backups protect data at fixed intervals but leave files created or changed
  between backups unprotected
- Journaling fills this gap by copying files the moment they are created or modified,
  minimising potential data loss
- A layered approach combining scheduled backups with real-time journaling provides
  the most comprehensive data protection strategy
- Testing backups and journaling regularly is essential — a backup that has never been
  tested may fail exactly when it is needed most
- Cloud backups like iDrive provide offsite protection against local hardware failures,
  ransomware, and accidental deletion

## Backup Types Covered

| Type | Description |
|------|-------------|
| Scheduled Backup | Copies selected folders at a fixed time on selected days |
| Cloud Drive Sync | Files dragged into the Cloud-Drive folder are immediately copied |
| Continuous Data Protection | Any changed file is automatically copied to iDrive in real-time |
| Differential Backup | Copies all changes since the last full backup |
| Incremental Backup | Copies only changes since the last backup of any type |

## Tools Used

| Tool | Purpose |
|------|---------|
| iDrive Free (idrive.com) | Cloud backup, scheduling, sync, and real-time journaling |
| Microsoft Word | Creating test documents to verify journaling behaviour |
| File Explorer | Navigating the Cloud-Drive folder and verifying synced files |

## Environment

- OS: Windows 11
- Tools: iDrive Free desktop application, Microsoft Word, File Explorer

<br>

<strong>[&copy; 2026 Ahndre Walters](https://github.com/AhndreWalters/Backups-and-Journaling/blob/main/LICENSE)</strong>
