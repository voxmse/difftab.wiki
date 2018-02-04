<u>MySQL</u><br />
`CREATE TABLE T1(N DECIMAL(18,0),V VARCHAR(100),D DATE,PRIMARY KEY(N,V));`<br />
`CREATE TABLE T2(N DECIMAL(18,0),V VARCHAR(100),D DATE,PRIMARY KEY(N,V));`<br />

The goal is to detect absent tables and tables with a changed columns' structure. We will simulate it by filtering the information_schema.COLUMNS table's output.

<u>Configuration file difftab_demo.xml</u><br />
`<cmp:config xmlns:cmp="http://mse.difftab" groupByKey="true">`<br />
  `<sourceDb name="MySqlDemo_1" schema="MSE" connectionUrl="jdbc:mysql://localhost:3306/information_schema;user=mse;password=pwdpwdpwd">`<br />
    `<table alias="T1">`<br />
	  `<query>`<br />
		`<![CDATA[`<br />
          `SELECT * FROM COLUMNS`<br />
	    `]]>`<br />
	  `</query>`<br />
	  `<column nameFilter="TABLE_SCHEMA" key="true"/>`<br />
	  `<column nameFilter="TABLE_NAME" key="true"/>`<br />
	`</table>`<br />
  `</sourceDb>`<br />
  `<sourceDb name="MySqlDemo_2" schema="MSE" connectionUrl="jdbc:mysql://localhost:3306/information_schema;user=mse;password=pwdpwdpwd">`<br />
    `<table alias="T1">`<br />
	  `<query>`<br />
		`<![CDATA[`<br />
          `SELECT * FROM COLUMNS WHERE NOT ((TABLE_NAME='T1' AND COLUMN_NAME='D') OR TABLE_NAME='T2')`<br />
	    `]]>`<br />
	  `</query>`<br />
	  `<column nameFilter="TABLE_SCHEMA" key="true"/>`<br />
	  `<column nameFilter="TABLE_NAME" key="true"/>`<br />
	`</table>`<br />
  `</sourceDb>`<br />
`</cmp:config>`<br />

<u>Command line</u><br />
`c:\TEMP\difftab>%JAVA_HOME%\bin\java -cp DiffTab.jar;mysql-connector-java-5.1.44-bin.jar mse.difftab.DiffTab difftab_demo.xml . 3000`<br />
`04.02.2018 11:34:35.492:INF:************* T1 *************`<br />
`04.02.2018 11:34:35.632:INF:exec:MySqlDemo_1:SQL execution is started`<br />
`04.02.2018 11:34:35.632:INF:exec:MySqlDemo_2:SQL execution is started`<br />
`04.02.2018 11:34:36.023:INF:exec:MySqlDemo_1:SQL execution is finished`<br />
`04.02.2018 11:34:36.039:INF:exec:MySqlDemo_2:SQL execution is finished`<br />
`04.02.2018 11:34:36.148:INF:read:MySqlDemo_2:started`<br />
`04.02.2018 11:34:36.148:INF:read:MySqlDemo_1:started`<br />
`04.02.2018 11:34:36.867:INF:read:MySqlDemo_2:finished:3231 rows`<br />
`04.02.2018 11:34:36.961:INF:read:MySqlDemo_1:finished:3235 rows`<br />
`04.02.2018 11:34:37.336:INF:sort:MySqlDemo_1.0:sort is started:`<br />
`04.02.2018 11:34:37.414:INF:sort:MySqlDemo_1.0:sort is finished:`<br />
`04.02.2018 11:34:37.414:INF:sort:MySqlDemo_2.0:sort is started:`<br />
`04.02.2018 11:34:37.476:INF:sort:MySqlDemo_2.0:sort is finished:`<br />
`04.02.2018 11:34:37.476:INF:compare:0:compare is started`<br />
`04.02.2018 11:34:37.554:INF:compare:0:compare is finished`<br />
`04.02.2018 11:34:37.586:INF:1 mismatches have been detected`<br />

The second parameter "." means we use the current directory to store application data and reports.<br />
The third parameter "3000" means we will generate trace output at the beginning/end of each stage(exec,read,sort,compare) and for each 3000ms in the course of a stage. 

<u>Report file T1.log</u><br />
`type;"MySqlDemo_1":"TABLE_NAME","TABLE_SCHEMA";count;hashIdx;"MySqlDemo_2":"TABLE_NAME","TABLE_SCHEMA";count;hashIdx;`<br />
`K;"test","t2";3;0;;;;`<br />
`D;"test","t1";3;0;"test","t1";2;1;`<br />

In the first line: "K" means we have a key discrepancy. The set of key columns' values was not found in the "MySqlDemo_2" datasource. We have 3 rows in the ('test','t2') key columns' group.

In the second line: "D" means we have a non-key discrepancy. The set of key columns' values was successfully found in the both datasources, but the sets of rows in this groups are different(row count or non-key columns's data). We have 3 rows in the ('test','t2') key columns' group of the "MySqlDemo_1" datasource and 2 rows in the "MySqlDemo_2" one.
hashIdx=0 means the hash of non-key columns for the group is the same as in the (0+1)=1st datasource
hashIdx=1 means respectively the same value as in the (1+1)=2nd datasource
 







