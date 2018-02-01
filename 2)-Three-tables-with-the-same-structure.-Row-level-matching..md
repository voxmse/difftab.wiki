<u>Oracle</u><br />
`CREATE TABLE T1(N NUMBER(18,0),V VARCHAR(100),D DATE,PRIMARY KEY(N,V)`<br />
`INSERT INTO T1 VALUES(1,'A',TO_DATE('31.12.2017 23:06:59','DD.MM.YYYY HH24:MI:SS'))`<br />
`INSERT INTO T1 VALUES(1,'B',TO_DATE('01.01.2018 12:05:18','DD.MM.YYYY HH24:MI:SS'))`<br />
`INSERT INTO T1 VALUES(1,'C',TO_DATE('01.03.2018 05:23:43','DD.MM.YYYY HH24:MI:SS'))`<br />

<u>MS SQL</u><br />
`CREATE TABLE T1(N NUMERIC(18,0),V VARCHAR(100),D DATE,PRIMARY KEY(N,V));`<br />
`INSERT INTO T1 VALUES(1,'A',CONVERT(DATETIME,'2017-12-31 23:06:59'));`<br />
`INSERT INTO T1 VALUES(1,'B',CONVERT(DATETIME,'2018-01-02 01:14:54'));`<br />

`CREATE TABLE T2(N NUMERIC(18,0),V VARCHAR(100),D DATE,PRIMARY KEY(N,V));`<br />
`INSERT INTO T1 VALUES(1,'B',CONVERT(DATETIME,'2018-01-02 01:14:54'));`<br />

<u>Configuration file difftab_demo.xml</u><br />
`<?xml version="1.0" encoding="UTF-8"?>`<br />
`<cmp:config xmlns:cmp="http://mse.difftab" groupByKey="false">`<br />
  `<sourceDb name="OracleDemo" schema="MSE" connectionUrl="jdbc:oracle:thin:@//localhost:1522/msepdb;defaultRowPrefetch=1000;user=mse;password=pwdpwdpwd">`<br />
    `<table nameFilter="T1"/>`<br />
  `</sourceDb>`<br />
  `<sourceDb name="MsSqlDemo_1" schema="dbo" connectionUrl="jdbc:sqlserver://localhost:1433;user=mse;password=pwdpwdpwd;databaseName=Test">`<br />
    `<table nameFilter="T1"/>`<br />
  `</sourceDb>`<br />
  `<sourceDb name="MsSqlDemo_2" schema="dbo" connectionUrl="jdbc:sqlserver://localhost:1433;user=mse;password=pwdpwdpwd;databaseName=Test">`<br />
    `<table nameFilter="T2" alias="T1"/>`<br />
  `</sourceDb>`<br />
`</cmp:config>`<br />

<u>Command line</u><br />
`c:\TEMP\difftab>%JAVA_HOME%\bin\java -cp DiffTab.jar;ojdbc8.jar;mssql-jdbc-6.2.2.jre8.jar mse.difftab.DiffTab difftab_demo.xml`<br />
`31.01.2018 21:45:56.910:INF:3 mismatches have been detected`<br />

<u>Report file T1.log</u><br />
`type;"MsSqlDemo":"N","V";count;"OracleDemo":"N","V";count;`<br />
`D;;;"1","C";1;`<br />
`D;"1","B";1;;;`<br />
`D;;;"1","B";1;`<br />

The "D" character in the "type" column of the report means we have discrepancies in the rows' data. As we can see, two rows from the "OracleDemo" datasource where are found in the "MySqlDemo" datasource. And in turn, one row from the "MySqlDemo" is not present in the "OracleDemo". Values of all table columns in conjunction with number of repetitions of each unique set of values of columns' data("count" column of the report) are used for row data comparison by the Full Outer Join algorithm. In addition to this the "(Primary)Key" columns "N" and "V" are serialized and their values are present in the report to allow us to find the rows in the database.