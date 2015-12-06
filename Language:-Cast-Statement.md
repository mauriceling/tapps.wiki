Casting data values of one or more series in a data frame from one data type to another. 

For example, casting from string (characters) to floating point values. The former (string or character data type) cannot be used for non-equality comparisons as it does not make sense to compare whether "apple" is more than or less than "APPLE". String or character data type can only be used for equality comparison. The latter (floating point values) can be used for non-equality comparisons; such as, whether 5 is more than 4.

Syntax:
    CAST <<id_list>> IN <ID> AS <datatype>