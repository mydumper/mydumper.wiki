# General

## Multithreading
mydumper use 1 thread per table by default
If you want to use multiple threads on table with integer primary key you must use -r/--rows 

## Providing knowledge  
Only use --trx-consistency-only if:
- you know that all the tables that you are going to dump are InnoDB 
- you don't care the consistency of your non-InnoDB tables
As this will reduce locking.

## Reduce locking
By default mydumper uses FTWRL but we have alternatives

### Lock all tables
If you use --lock-all-tables, mydumper will select all the tables based on your filters and execute LOCK TABLE. 

### Percona Server
Since https://github.com/mydumper/mydumper/issues/678 was implemented on v0.13.1-1 and https://github.com/mydumper/mydumper/issues/899 was implemented on v0.14.1-1, we might safely use --no-locks


