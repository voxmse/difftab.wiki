### <u>Prepare RowHash/RowKey files for the CSV datasource</u>

<u>T1.CSV file in the current directory</u><br/>
`1,A,31.12.2017 23:07:00`<br/>
`1,B,01.01.2018 12:05:18`<br/>
`1,C,01.03.2018 05:23:43`<br/>

<u>Configuration file difftab_demo_prepare.xml</u><br/>
`<cmp:config xmlns:cmp="http://mse.difftab" action="PREPARE_FILES_NOSORT">`<br/>
  `<sourceDb name="CsvDemo" connectionUrl="jdbc:relique:csv:.;timeZoneName=Europe/Kiev;timestampFormat=dd.MM.yyyy HH:mm:ss;separator=,;fileExtension=.CSV;columnTypes=Long,String,Timestamp;suppressHeaders=true;headerline=N,V,D">`<br/>
    `<table nameFilter="T1">`<br/>
	  `<column nameFilter="N" key="true"/>`<br/>
	  `<column nameFilter="V" key="true"/>`<br/>
	  `<column nameFilter="D" key="true"/>`<br/>
    `</table>`<br/>
  `</sourceDb>`<br/>
`</cmp:config>`<br/>

<u>Command line</u><br />
`c:\TEMP\difftab>%JAVA_HOME%\bin\java -cp DiffTab.jar;ojdbc8.jar;csvjdbc-1.0-34.jar mse.difftab.DiffTab difftab_demo_prepare.xml`<br/>

The "CsvDemo" subdirectory is created:<br/>
`c:\TEMP\difftab>dir CsvDemo`<br/>
`04.02.2018  23:16    <DIR>          .`<br/>
`04.02.2018  23:16    <DIR>          ..`<br/>
`04.02.2018  23:16               686 PREPARED.XML`<br/>
`04.02.2018  23:16                66 T1.0.D`<br/>
`04.02.2018  23:16               102 T1.0.K`<br/>

You may relocate it, if you need it. The PREPARED.XML file contains a description for this prepared datasource.

`<?xml version="1.0" encoding="UTF-8" standalone="yes"?>`<br/>
`<ns2:prepared xmlns:ns2="http://mse.difftab/prepared" hashMethod="MD5" idCharset="ISO-8859-15">`<br/>
    `<table name="T1" alias="T1" groupByKey="false" rows="3" numberOfFiles="1">`<br/>
        `<columns>`<br/>
            `<column name="D" alias="D" jdbcClassName="Timestamp" hasherClassName="TIMESTAMP" hashIdx="1" keyIdx="1" dataLength="255"/>`<br/>
            `<column name="V" alias="V" jdbcClassName="String" hasherClassName="STRING" hashIdx="3" keyIdx="3" dataLength="255"/>`<br/>
            `<column name="N" alias="N" jdbcClassName="Long" hasherClassName="LONG" hashIdx="2" keyIdx="2" dataLength="255"/>`<br/>
        `</columns>`<br/>
    `</table>`<br/>
`</ns2:prepared>`<br/>

 ### <u>Compare with Oracle's data</u>

<u>Oracle</u><br />
`CREATE TABLE T1(N NUMBER(18,0),V VARCHAR(100),D DATE,PRIMARY KEY(N,V)`<br />
`INSERT INTO T1 VALUES(1,'A',TO_DATE('31.12.2017 23:06:59','DD.MM.YYYY HH24:MI:SS'))`<br />
`INSERT INTO T1 VALUES(1,'B',TO_DATE('01.01.2018 12:05:18','DD.MM.YYYY HH24:MI:SS'))`<br />
`INSERT INTO T1 VALUES(1,'C',TO_DATE('01.03.2018 05:23:43','DD.MM.YYYY HH24:MI:SS'))`<br />

<u>Configuration file difftab_demo_prepare.xml</u><br/>
`<cmp:config xmlns:cmp="http://mse.difftab">`<br/>
  `<sourceDb name="OracleDemo" connectionUrl="jdbc:oracle:thin:@//localhost:1522/msepdb;defaultRowPrefetch=1000;user=mse;password=pwdpwdpwd">`<br/>
    `<table nameFilter="T1">`<br/>
	  `<column nameFilter="N" key="true"/>`<br/>
	  `<column nameFilter="V" key="true"/>`<br/>
	  `<column nameFilter="D" key="true"/>`<br/>
    `</table>`<br/>
  `</sourceDb>`<br/>
  `<sourcePrepared name="CsvDemo"/>`<br/>
`</cmp:config>`<br/>

<u>Command line</u><br/>
`c:\TEMP\difftab>%JAVA_HOME%\bin\java -cp DiffTab.jar;ojdbc8.jar;csvjdbc-1.0-34.jar mse.difftab.DiffTab difftab_demo.xml`<br/>
`05.02.2018 00:12:01.318:INF:2 mismatches have been detected`<br/>

<u>Report file T1.log</u><br/>
`type;"CsvDemo":"D","N","V";count;"OracleDemo":"D","N","V";count;`<br/>
`D;;;"1","A","31.12.2017 23:06:59.000000000";1;`<br/>
`D;"1","A","31.12.2017 23:07:00.000000000";1;;;`<br/>


