<u>Oracle</u><br />
`CREATE TABLE T1(N NUMBER(18,0),V VARCHAR(100),D DATE,PRIMARY KEY(N,V)`<br />
`INSERT INTO T1 VALUES(1,'A',TO_DATE('31.12.2017 23:06:59','DD.MM.YYYY HH24:MI:SS'))`<br />
`INSERT INTO T1 VALUES(1,'B',TO_DATE('01.01.2018 12:05:18','DD.MM.YYYY HH24:MI:SS'))`<br />
`INSERT INTO T1 VALUES(1,'C',TO_DATE('01.03.2018 05:23:43','DD.MM.YYYY HH24:MI:SS'))`<br />

<u>MS SQL</u><br />
`CREATE TABLE T1(N NUMERIC(18,0),V VARCHAR(100),D DATE,PRIMARY KEY(N,V));`<br />
`INSERT INTO T1 VALUES(1,'A',CONVERT(DATETIME,'2017-12-31 23:06:59'));`<br />
`INSERT INTO T1 VALUES(1,'B',CONVERT(DATETIME,'2018-01-02 01:14:54'));`<br />

<u>MS SQL</u><br />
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

We use the "alias" XML attribute to "rename" T2 table for comaparison. 

<u>Command line</u><br />
`c:\TEMP\difftab>%JAVA_HOME%\bin\java -cp DiffTab.jar;ojdbc8.jar;mssql-jdbc-6.2.2.jre8.jar mse.difftab.DiffTab difftab_demo.xml`<br />
`01.02.2018 17:41:35.696:INF:5 mismatches have been detected`<br />

<u>Report file T1.log</u><br />
`type;"MsSqlDemo_1":"N","V";count;"MsSqlDemo_2":"N","V";count;"OracleDemo":"N","V";count;`<br />
`D;;;;;"1","C";1;`<br />
`D;"1","B";1;;;;;`<br />
`D;;;"1","B";1;;;`<br />
`D;"1","A";1;;;"1","A";1;`<br />
`D;;;;;"1","B";1;`<br />

The report is self-explanatory
