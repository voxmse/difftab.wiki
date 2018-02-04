`CREATE TABLE t1(n NUMERIC(18,0),v VARCHAR(100),d TIMESTAMP,PRIMARY KEY(n,v));`<br/>
`INSERT INTO t1 VALUES(1,'C',TO_TIMESTAMP('01.03.2018 05:23:43','DD.MM.YYYY HH24:MI:SS'));`<br/>
`INSERT INTO t1 VALUES(1,'A',TO_TIMESTAMP('31.12.2017 23:06:59','DD.MM.YYYY HH24:MI:SS'));`<br/>
`INSERT INTO t1 VALUES(1,'B',TO_TIMESTAMP('01.01.2018 12:05:18','DD.MM.YYYY HH24:MI:SS'));`<br/>

<u>Configuration file difftab_demo.xml</u><br />
`<cmp:config xmlns:cmp="http://mse.difftab" action="DISPLAY_CHECK_SUM">`<br/>
  `<sourceDb name="PostgreSqlDemo" connectionUrl="jdbc:postgresql://localhost/testdb;user=mse;password=pwdpwdpwd">`<br/>
    `<table nameFilter="t1"/>`<br/>
  `</sourceDb>`<br/>
`</cmp:config>`<br/>

<u>Command line</u><br />
`c:\TEMP\difftab>%JAVA_HOME%\bin\java -cp DiffTab.jar;ojdbc8.jar;postgresql-42.2.1.jar mse.difftab.DiffTab difftab_demo.xml`<br/>
`04.02.2018 20:45:35.993:INF:CheckSum:PostgreSqlDemo:T1:980947E289EA913B92474C38944FB03A`<br/>
