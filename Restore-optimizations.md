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