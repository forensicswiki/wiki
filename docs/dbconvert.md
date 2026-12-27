---
tags:
  - Commercial Software
  - Database
  - Vendor
---
DBConvert is a software vendor that makes database migration and replication tools. It also has
a free online viewer for Microsoft SQL Server files. The viewer is a web page: there is nothing
to install, and the file is read in the browser and not uploaded. In digital forensics it can be
used for a first look at the tables of a database file or backup when no Microsoft SQL Server
installation is available.

## Products

### SQL Server Viewer

The SQL Server Viewer is a free web application that reads Microsoft SQL Server data files (MDF
and NDF) and full backups (BAK) without Microsoft SQL Server. The file is read inside
the browser tab and is not uploaded. It opens files read-only.

#### Supported input

* MDF files of Microsoft SQL Server 2005 to 2025, with their NDF files.
* Full backups, compressed or not, also split into parts. Tested from Microsoft SQL Server
  2008 R2, compressed backups from Microsoft SQL Server 2012.
* Tables, their columns, types and keys. The text of views, stored procedures, functions and
  triggers is shown but not executed.
* Results can be exported as CSV, JSON or Parquet. Without a paid plan an export holds the
  first 10,000 rows. Queries use DuckDB SQL, not T-SQL.

#### Digital forensics tradeoffs

* It is not a validated forensic tool. It computes no hashes, keeps no audit log and produces
  no report. Work on a copy and verify the results with another tool, see
  [cross-tool validation](reproducibility.md#cross-tool-validation).
* Deleted rows are not recovered. Rows marked as deleted are skipped.
* The transaction log (LDF) is not read, so changes not yet written to the MDF are missing.
  Differential and log backups do not open. See [SQL Log File (LDF)](sql_log_file_(ldf).md).
* Encrypted databases (TDE) and encrypted backups do not open. Text of objects created with
  encryption cannot be read.
* Columnstore, memory-optimized and external tables are listed without their rows. Values that
  are not stored in the file, such as non-persisted computed columns, FILESTREAM and Always
  Encrypted values, are left out and named in a warning.
* Some values are shown differently: datetime2(7) is cut to microseconds, trailing spaces of
  char and nchar are removed, and types such as xml, geometry and hierarchyid are shown as
  stored bytes.
* Damaged pages lose their rows. The viewer reports how many pages were lost.
* The browser holds about 1 GB of loaded tables. A larger table shows only its first rows.
* It is a web page: the code is loaded from the vendor's server and can change between
  sessions, so record the date of use. Usage statistics without file names or contents can be
  sent to the vendor.

## External Links

* [Official website](https://streams.dbconvert.com/)
* [SQL Server Viewer](https://streams.dbconvert.com/mdf-viewer)
* [Supported files and limits](https://streams.dbconvert.com/docs/online-viewers/sql-server)
