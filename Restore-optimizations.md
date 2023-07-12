# myloader
In order to optimize imports with myloader, we recommend you to use this settings:
* --innodb-optimize-keys: It will split the table in 3 pieces when possible. It will create the table with only the columns and primary key, then it will add the secondary index and finally it will add the constraints.
* --disable-redo-log: It will reduce write operations. It should not be use in a running production server.

# Database configuration
If you need to speed up a restore process, you should review this variables:
```
innodb_flush_method = O_DIRECT
innodb_autoinc_lock_mode = 2
performance_schema = 0
sync_binlog = 0
innodb_flush_log_at_trx_commit != 1
innodb_doublewrite = 0
```
take into consideration that most of them needs a restart of MySQL, as they are not dynamic variables and not recommended for a main production server. 