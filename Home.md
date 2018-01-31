_**DiffTab**_ is a fast data comparison tool that calculates and displays differences between two or more DB tables(sets of rows). 

## **Algorithm**
As git does, we compare hash sum of row data. If two rows have the same hash sum, it would treat those rows as identical. As the result of compareason, the generated report consists of IDs of rows unique(including N of repetitions) for each datasource. Another possibility is to compare groups of rows(GROUP BY column_list) using the same algorithm.

There are two consecutive steps of execution:
1. Select data and prepare row checkusum and row ID files for each table of each datasource(remote or local execution)
2. Compare the prepared files and generate reports

## **Features and requirements**

<u>System requirements</u>
* Java 8 SE
* At least 256 MB of RAM available for the application
* Some amount of storage for prepared RowCheckSum/RowId files and generated reports
* JDBC drivers for your datasources are not included in the application and should be installed apart

<u>Supported datasource types (JDBC drivers)</u>
* Oracle (oracle.jdbc.OracleDriver)
* Microsoft Sql Server (com.microsoft.sqlserver.jdbc.SQLServerDriver)
* PostgreSQL (org.postgresql.Driver)
* MySQL (com.mysql.jdbc.Driver)
* Plain Text Files (org.relique.jdbc.csv.CsvDriver)

<u>Supported data types(groups of mutually comparable types)</u>
* Char, Varchar(2)
* Number, Decimal, Integer, Float, Double, ...
* Boolean
* Date, Timestamp
* Lob, Clob

<u>Supported checksum algorithms</u>
* MD5 128 (default)
* Murmur2 160
* SHA1 160
* SHA2 256

<u>Tables' selection modes</u>
* Common tables present in all given datasources
* Selected tables (default)

<u>Row ID</u>
* PK column list (by default)
* DB dependent RowId (ROWID, %%physloc%%, ctid, ...)
* Custom list of columns

## **Usage**
The _**DiffTab**_ command(Java JAR-packaged application) is invoked from the command line, passing it one, two or three parameters: _ConfigFilePath [WorkDir [TraceMs]]_. A set of .log files(one per table) is created in the given _WorkDir_ directory.

_ConfigFilePath_ : XML file, the description of what we want to compare(DB connections, which tables(queries) to compare, which columns to comapre, ID(set_of_columns|ROWID), whether to compare ROWs or GROUPS_OF_ROWs(GROUP BY), hash sum algorithm, etc. See msd/difftab/config.xsd for the XSD schema of such file.

_WorkDir_ : working directory, where prepared files, application reports and logs are stored. The current directory by default. 

_TraceMs_ : progress log cycle time. No progress output by default.


Lets create two tables(one is situated on Oracle DB and the second one on MsSql) with the same name **T1**(for simplicity's sake) and "almost" the same set of data:

<u>Oracle</u>

`CREATE TABLE T1(N NUMBER,V VARCHAR2(100),D DATE,PRIMARY KEY(N,V));`<br>
`INSERT INTO T1 VALUES(1,'A',TO_DATE('31.12.2017','DD.MM.YYYY'));`<br>
`INSERT INTO T1 VALUES(1,'B',TO_DATE('01.01.2018','DD.MM.YYYY'));`<br>
`INSERT INTO T1 VALUES(1,'C',NULL);`<br>
`INSERT INTO T1 VALUES(1,'A',TO_DATE('31.12.2017','DD.MM.YYYY'));`<br>

<u>MS SQL</u>




  
