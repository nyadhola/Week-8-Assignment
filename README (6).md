# Week 8 Assignment: MySQL Database Backup and Restore

## Overview
This repository contains the solutions for the **Week 8 Assignment: MySQL Database Backup and Restore**. It demonstrates how to create logical backups of a single MySQL database (`sales`) as well as all databases on a MySQL server using the `mysqldump` command-line utility, along with explanations of why regular and full backups are essential for recovery and server migrations.

## Repository Structure
```text
week-8-sql-assignment/
├── answer.sql    # Documented mysqldump commands and explanations for Questions 1–2
└── README.md     # Project documentation, prerequisites, and usage instructions
```

## Prerequisites
- **Database Management System:** MySQL Server (`sales` database available on your local instance)
- **Command-Line Utility:** `mysqldump` (included with standard MySQL Server / Client installations)
- **Terminal / Tools:** System terminal (Command Prompt, PowerShell, Bash, or Zsh), MySQL Workbench, and Visual Studio Code

## Assignment Questions Covered (`answer.sql`)
1. **Creating a Complete Database Backup (`sales`):**
   - Uses `mysqldump -u root -p sales > sales_backup.sql` to export the schema and data of the `sales` database into `sales_backup.sql` while prompting securely for the `root` password.
   - Explains each flag and why regular backups protect against accidental data loss, failed migrations, and hardware failure.
2. **Backing Up All Databases:**
   - Uses `mysqldump -u root -p --all-databases > all_databases_backup.sql` to export every database on the MySQL server into `all_databases_backup.sql`.
   - Explains why full-server backups are critical before migrating to another server to ensure completeness and a reliable rollback point.

## How to Test the Commands
1. Open your system terminal (Command Prompt, PowerShell, or Bash/Zsh).
2. Navigate to your project directory:
   ```bash
   cd week-8-sql-assignment
   ```
3. Run the single-database backup command and enter your MySQL `root` password when prompted:
   ```bash
   mysqldump -u root -p sales > sales_backup.sql
   ```
4. Run the all-databases backup command and enter your MySQL `root` password when prompted:
   ```bash
   mysqldump -u root -p --all-databases > all_databases_backup.sql
   ```
5. Verify that `sales_backup.sql` and `all_databases_backup.sql` were created in your directory (note: avoid committing large `.sql` dump files to GitHub unless required).
