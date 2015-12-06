Loading data from an external file.

**Syntax:** 

1. **LOAD CSV FILENAME AS ID**: Loading a comma-separated value (CSV) file, with series names as header, as a data frame object.

1. **LOAD NOHEADER CSV FILENAME AS ID**: Loading a comma-separated value (CSV) file, without series names as header, as a data frame object.

1. **LOAD SESSION FROM FILENAME**: Loading a previously saved session.

where
* ID is the object where external data is to be loaded into
* FILENAME is the external file containing the data to be loaded