This document explains how mydumper gets a consistent backup, what options do we have that alter the behavior and use cases.

# Consistent backup
To get a consistent backup, mydumper needs to send `FLUSH TABLE WITH READ LOCK` in the main connection, so threads can connect to the database at the same point in time. Once all the threads execute `START TRANSACTION WITH CONSISTENT SNAPSHOT`, we are going to send a DDL level lock if it is available as it depends on the version of the database and finally release the `FLUSH TABLE WITH READ LOCK` with an `UNLOCK TABLES`.



# Options that affects locking mechanism 

  -k, --no-locks
This instruction will avoid to execute the temporary shared read lock causing inconsistent backups.

  --no-backup-locks               Do not use Percona backup locks
Percona implemented in 5.6.16-64.0 and discarded in 8.0 a mechanism to `block updates to non-transactional tables and DDL statements for all tables`. This options force to avoid the usage of this lock. 

  --lock-all-tables               Use LOCK TABLE for all, instead of FTWRL
Instead of using FTWRL, mydumper is going to use LOCK TABLE for the tables that needs to be dump.

  --less-locking                  Minimize locking time on InnoDB tables.
If you have InnoDB and non-InnoDB tables, then the UNLOCK TABLES that releases the FTWRL will stay up to the last non-InnoDB table is dump. With this option, the non-InnoDB tables are locked individually releasing the FTWRL earlier.
 

