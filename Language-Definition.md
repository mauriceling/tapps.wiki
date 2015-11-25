    statement : set_statement
              | load_statement
              | show_statement

    set_statement : SET DISPLAYAST ID SEMICOLON
                  | SET DISPLAYAST ID
                  | SET CWD FOLDER SEMICOLON
                  | SET CWD FOLDER

    load_statement : LOAD CSV FILENAME AS ID SEMICOLON
                   | LOAD CSV FILENAME AS ID

    show_statement : SHOW ASTHISTORY SEMICOLON
                   | SHOW ASTHISTORY
                   | SHOW ENVIRONMENT SEMICOLON
                   | SHOW ENVIRONMENT
                   | SHOW HISTORY SEMICOLON
                   | SHOW HISTORY
                   | SHOW PLUGIN LIST SEMICOLON
                   | SHOW PLUGIN LIST 
                   | SHOW PLUGIN ID SEMICOLON
                   | SHOW PLUGIN ID 
                   | SHOW SESSION SEMICOLON
                   | SHOW SESSION