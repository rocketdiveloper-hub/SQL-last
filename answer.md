# Database Backup Assignment

## Question 1: Creating a Complete Database Backup

### Command

```bash
mysqldump -u root -p sales > sales_backup.sql
```

### Explanation

- `mysqldump` is the MySQL utility that creates a logical backup of a database. It writes out the SQL statements (`CREATE TABLE`, `INSERT`, etc.) needed to rebuild the database.
- `-u root` connects to the MySQL server as the `root` user.
- `-p` makes MySQL prompt for the password, so it is not typed in the command or saved in the shell history.
- `sales` is the name of the database to back up.
- `> sales_backup.sql` redirects the output into a file named `sales_backup.sql`.

### Why regular backups are important

- **Protection against data loss:** hardware failure, accidental `DROP` or `DELETE` statements, or software bugs can destroy data.
- **Security incidents:** a backup lets you recover from ransomware or malicious changes.
- **Safe changes:** a backup taken before major changes (updates, schema changes) lets you roll back if something goes wrong.
- **Business continuity:** it reduces downtime and data loss after a failure.
- **Migration and testing:** the file can be restored on another server or in a test environment.

To restore the backup:

```bash
mysql -u root -p sales < sales_backup.sql
```

---

## Question 2: Backing Up All Databases

### Command

```bash
mysqldump -u root -p --all-databases > all_databases_backup.sql
```

### Explanation

- `--all-databases` exports every database on the server (including `sales`), together with their tables and data.
- `-u root` connects as the `root` user.
- `-p` prompts for the password.
- `> all_databases_backup.sql` saves the output to `all_databases_backup.sql`.

### Why backing up all databases matters before a server migration

- **Nothing is left behind:** every database, table and record is captured, so no application loses data in the move.
- **Safety net:** if the migration fails or is interrupted, the original data can be restored.
- **Consistency:** all databases come from the same point in time, which is easier to restore than many separate backups.
- **Verification:** the backup can be compared with the new server after migration to confirm that everything arrived correctly.
- **Rollback option:** the old server can be recovered quickly if problems appear on the new one.

To restore all databases:

```bash
mysql -u root -p < all_databases_backup.sql
```
