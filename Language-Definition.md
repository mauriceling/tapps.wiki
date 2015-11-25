`   

    statement : set_statement
              | load_statement
              | show_statement

    set_statement : SET DISPLAYAST ID SEMICOLON
                  | SET DISPLAYAST ID

    load_statement : LOAD CSV FILENAME AS ID SEMICOLON
                   | LOAD CSV FILENAME AS ID

    show_statement : SHOW ASTHISTORY SEMICOLON
                   | SHOW ASTHISTORY
                   | SHOW ENVIRONMENT SEMICOLON
                   | SHOW ENVIRONMENT
                   | SHOW HISTORY SEMICOLON
                   | SHOW HISTORY
`