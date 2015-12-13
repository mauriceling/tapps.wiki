Save an object into an external file. Current objects that can be saved:
* the current session
* a data frame

**Syntax:** 

1. **SAVE SESSION AS FILENAME**

1. **SAVE DATAFRAME ID AS CSV FILENAME**

where
* FILENAME is the file name (just file name, not entire path) to be saved in. Note that the file will be written into the current working directory.

Example:

    # Set relative current working directory and load a CSV file
    set rcwd data
    load csv STI_2015.csv as STI

    # Save the current session
    save session as example_session.txt

### Advanced Topics ###
1. Bytecodes generated are:
    * savesession