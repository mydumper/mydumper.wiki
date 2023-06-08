We have mainly 3 files extensions:
* .sql ~~ or .sql.gz ~~
* metadata ~~ or .metadata ~~
* ~~ .checksum or .checksum.gz (we should be removing .gz for checksum in the future) ~~
* .dat which is used with LOAD DATA

We have removed the .metadata and .checksum files. We moved that info to the metadata file.
So, nowadays we are going to be support .gz and .zst suffixes internally. We also include the files with suffixes set in --exec-per-thread-extension.


