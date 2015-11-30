    statement : set_statement
              | load_statement
              | cast_statement
              | show_statement
              | describe_statement
              | shell_statement
              | new_statement
              | delete_statement
              | select_statement
              | runplugin_statement

    set_statement : SET DISPLAYAST ID
                  | SET CWD FOLDER
                  | SET SEPARATOR separators
                  | SET FILLIN fillin_options
                  | SET PARAMETER ID IN ID AS ID
                  | SET PARAMETER DATAFRAME IN ID AS ID

    load_statement : LOAD CSV FILENAME AS ID
                   | LOAD NOHEADER CSV FILENAME AS ID

    cast_statement : CAST id_list IN ID AS datatype

    show_statement : SHOW ASTHISTORY
                   | SHOW ENVIRONMENT
                   | SHOW HISTORY
                   | SHOW PLUGIN LIST 
                   | SHOW PLUGIN ID 
                   | SHOW SESSION
                   | SHOW DATAFRAME
                   | SHOW PARAMETER

    describe_statement : DESCRIBE ID

    shell_statement : PYTHONSHELL

    new_statement : NEW ID PARAMETERS AS ID
                  | NEW ID DATAFRAME FROM ID plocation

    delete_statement : DELETE DATAFRAME ID
                     | DELETE PARAMETER ID

    select_statement : SELECT FROM ID AS ID
                     | SELECT FROM ID AS ID WHERE binop value
                     | SELECT FROM ID AS ID WHERE ID binop value

    runplugin_statement : RUNPLUGIN ID SEMICOLON
                        | RUNPLUGIN ID

The expansions / recursives:

    id_list : ALL
            | ID
            | id_list DELIMITER ID

    value : number_value | id_value

Finally, the terminals:

    binop : DELIMITER | GE | LE | EQ | NE

    datatype : ALPHA | NONALPHA | FLOAT | REAL | INTEGER

    fillin_options : NUMBER | ID

    id_value : ID | STRING

    number_value : NUMBER

    plocation : RESULTS | DATAFRAME

    separators : DELIMITER | COMMA | COLON | SEMICOLON | RIGHTSLASH
               | BAR | DOT | PLUS | MINUS | TIMES
               | DIVIDE | GT | LT