_**DiffTab**_ is a data comparison tool that calculates and displays differences between two or more DB tables(sets of rows). 

## **Algorithm**
As git does, we compare hash sum of row data. If two rows have the same hash sum, it would treat those rows as identical. As the result of compareason, the generated report consists of IDs of rows unique(including N of repetitions) for each datasource. Another possibility is to compare groups of rows(GROUP BY column_list) using the same algorithm.


## **Usage**
The _**DiffTab**_ command is invoked from the command line, passing it one, two or three parameters: _ConfigFilePath_ _WorkDir_ _TraceMs_. A set of .log files(one per table) is created in the given _WorkDir_ directory.