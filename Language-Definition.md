    statement : set_statement
              | load_statement
              | show_statement
              | shell_statement

    set_statement : SET DISPLAYAST ID SEMICOLON
                  | SET DISPLAYAST ID
                  | SET CWD FOLDER SEMICOLON
                  | SET CWD FOLDER
                  | SET SEPARATOR separators SEMICOLON
                  | SET SEPARATOR separators
                  | SET FILLIN NUMBER SEMICOLON
                  | SET FILLIN NUMBER

    load_statement : LOAD CSV FILENAME AS ID SEMICOLON
                   | LOAD CSV FILENAME AS ID
                   | LOAD NOHEADER CSV FILENAME AS ID SEMICOLON
                   | LOAD NOHEADER CSV FILENAME AS ID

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

    shell_statement : PYTHONSHELL

    separators : DELIMITER | COMMA | COLON | SEMICOLON | RIGHTSLASH
               | BAR | DOT | PLUS | MINUS | TIMES
               | DIVIDE | GT | LT