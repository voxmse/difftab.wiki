_**DiffTab**_ is a fast heterogeneous data comparison tool that detects and reports differences or|and similarities between two or more SQL DB tables/NoSQL tablelike structures (sets of rows). May be used for a data replication validation, fast data warehouse refreshment, table's checksum calculation, validation of ETL development/SQL optimisation, etc. >>100'000 rows per second without any processing on DB side.

## **Algorithm**
As git does, we compare hash sum of row data. If two rows/groups_of_columns have the same hash sum, it would treat those rows as identical. 

There are two mode of compareason(the internally implemented full outer join algorythm is used):
* Match datasources by a "syntetic" hash code for the full set of concerned columns. The mode is limited because in the report we can only see the facts of absence of the row(columnset) in another datasource(s). After that you may continue the investigation of the detected discrepancies using the logged values of key columns. 
* Match datasources by hash code of key(serialized|logged) columns(GROUP BY) + match by the summary hash code of the rest of the concerned columns of rows with the same GROUP BY hash code. In this case the application of the full outer join algorythm is more evident and for each unique set of key(GROUP BY, serialized) columns you can see why the discrepancy is detected(for each datasource: N of rows in the group, hashsum for the rest of columns). 

The utility works in two consecutive independent steps(may be used to adapth the utility to your needs) :
1. Select data and prepare row checkusum and row ID(serialized values of key columns) files for each table of each datasource(either remote or local execution is possible)
2. Compare the prepared files and generate reports

## **Features and requirements**

<u>System requirements</u>
* Java 8 SE
* At least 256 MB of RAM available for the application
* Some amount of storage for prepared RowCheckSum/RowId files and generated reports
* JDBC drivers for your datasources are not included in the application and should be installed apart

<u>DB privileges</u>
* Select the concerned data
* Get list of available tables
* Get list of available columns

<u>Supported datasource types (JDBC drivers)</u>
* Oracle (oracle.jdbc.OracleDriver)
* Microsoft Sql Server (com.microsoft.sqlserver.jdbc.SQLServerDriver)
* PostgreSQL (org.postgresql.Driver)
* MySQL (com.mysql.jdbc.Driver)
* Plain Text and DBF files (org.relique.jdbc.csv.CsvDriver)
* MongoDB (difftab.jdbc.mongo)
* Cassandra (difftab.jdbc.cassandra)

<u>Supported data types(groups of mutually comparable types)</u>
* (N)Char, (N)Varchar(2), CLOB, Long, Text, ...
* RAW, Binary, BLOB, ....
* Number, Decimal, Integer, Float, Double, ...
* Boolean
* Date, Timestamp, ...
* Time
* ROWID, ObjectId, UUID, ...
* Map
* List
* Set

<u>Supported checksum algorithms</u>
* MD5 128 (default)
* SHA1 160
* SHA2 256

<u>Tables' selection modes</u>
* Common tables present in all given datasources
* Selected tables/queries (default)

<u>Key columns' list</u>
* PK column list (by default)
* DB dependent RowId (ROWID, %%physloc%%, ctid, ...)
* Custom list of columns

## **How to compile**
1. Install Java 8 SE JDK
2. Install maven
3. Download and unzip the ZIP of the project. See the "<>Code" tab
4. cd difftab-master
5. mvn package

## **Usage**
The _**DiffTab**_ command(Java JAR-packaged application) is invoked from the command line, passing it one, two or three parameters: _ConfigFilePath [WorkDir [TraceMs]]_

_ConfigFilePath_ : XML file, the description of what we want to compare(DB connections, which tables(queries) to compare, which columns to comapre, ID(set_of_columns|ROWID), whether to compare ROWs or GROUPS_OF_ROWs(GROUP BY), hash sum algorithm, etc. See **https://github.com/voxmse/difftab/blob/master/src/main/java/mse/difftab/config.xsd** for the XSD schema of such file.

_WorkDir_ : working directory, where prepared files, application reports and logs are stored. The current directory by default. 

_TraceMs_ : progress log cycle time. No progress output by default.

A set of .log files(one per table) is created in the given _WorkDir_ directory.

## **Examples**
* [[Two tables(Oracle,MsSql) with the same name. The same table structure. Row level matching.]]
* [[Test of perf. 100'000'000 rows]]
* [[Three tables(Oracle,MsSql,MsSql) with different names. The same table structure. Row level matching.]]
* [[Two queries(MySql,MySql). The same column set. Group_of_rows level matching. With trace.]]
* [[Calculate checksum for a PostgreSQL table.]]
* [[Two tables(CSV file,Oracle).Compare in 2 steps(prepare RowHash RowKey files for CSV datasource; compare with Oracle table data)]]
* [[Incremental refresh of DWH table]]

## **In development**
* Support of authentication for the Cassandra JDBC driver
* NoSQL examples
* Secondary(non-grouping,for the sake of serialization only) keys for groupByKey="true"
* Example of an incremental refresh of DWH table using https://github.com/voxmse/cptab
* Support of TupleValue and LocalDate datatypes(Cassandra)
* Support of XML and JSON column datatypes


## **Any Questions/ideas ?**
* skype: vox mse
* email: voxmse@gmail.com
