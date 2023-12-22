# mydumper split options
mydumper is able to perform multiple selects over the same table. However, before reaching the point to perform SELECT, it needs to determine the best strategy per table depending the parameters that the user has selected. 

## File split
When mydumper starts to write on a file, it might reach the limit that the user sets on --chunk-filesize/-F this means that the file will be rotated and a new one will be created. 

## Table split
Depending on the table structure there are 3 possible strategy to dump the table:

### Partitions
You can split by partitions using --split-partitions. This option has precedence over --rows/-r, which means that if you have a partitioned table which has an integer primary key and you use both options, the table will be split based on the partitions, not the integer. 

### By Primary Key
To enable the split of the table by primary key, we need to use the --rows/-r option. With this option you are going to configure 3 important variables: min_rows, starting_point and max_rows.
The accepted values for the parameter are:
* A single number which is going to be use for min_rows, starting_point and max_rows.
* 2 values like value1:value2 which means that value1 is going to be used for min_rows and starting_point and value2 for max_rows.
* The 3 values like min_rows:starting_point:max_rows

If you want to split by Primary Key you must consider that min_rows must be greater than the value reported on the column Rows in `SHOW TABLE STATUS`, otherwise a full table scan will be performed.

### No split
If the table is not partitioned or it doesn't have a primary key that we can use, mydumper will perform a full table scan.