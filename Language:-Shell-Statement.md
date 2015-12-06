Launch a language-specific interpreter within TAPPS. 

**Syntax:** 

1. **PYTHONSHELL**: Launch a Python interpreter.

Example (from https://github.com/mauriceling/tapps/blob/master/examples/example_02.py):

    # Set relative current working directory and load a CSV file
    set rcwd data
    load csv STI_2015.csv as STI

    # Launch a Python interpreter within TAPPS
    pythonshell

### Advanced Topics ###
1. Bytecodes generated are:
    * pythonshell