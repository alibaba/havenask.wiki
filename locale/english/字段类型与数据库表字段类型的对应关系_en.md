<div class="lake-content" typography="classic"><h2 id="s6y5o" style="font-size: 24px; line-height: 32px; margin: 21px 0 5px 0"><span class="ne-text">Mappings between data types in Havenask and data types in MaxCompute</span></h2>



Data type in Havenask | Data type in MaxCompute

-- | --

TEXT | String types such as VARCHAR and STRING

STRING | String types such as VARCHAR and STRING

INT8 | TINYINT for a single value; string types such as VARCHAR and STRING for multiple values, which are separated by using "\x1D"('^]').

UINT8 | TINYINT for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

INT16 | TINYINT or SMALLINT for a single value and string types such as VARCHAR and STRING for multiple values, which are separated with "\x1D"('^]').

INT16 | TINYINT or SMALLINT for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

INTEGER | TINYINT or SMALLINT for a single value and string types such as VARCHAR and STRING for multiple values, which are separated with "\x1D"('^]').

UINT32 | TINYINT, SMALLINT, or INT for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

INT64 | TINYINT, SMALLINT, INT, or BIGINT for a single value and string types such as VARCHAR and STRING for multiple values, which are separated with "\x1D"('^]').

UINT64 | TINYINT, SMALLINT, INT, or BIGINT for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

FLOAT | FLOAT or INTEGER within the FLOAT range for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

DOUBLE | DOUBLE, FLOAT, or INTEGER for a single value and string types such as VARCHAR and STRING for multiple values, which are separated with "\x1D"('^]').

LOCATION | String types such as VARCHAR and STRING

LINE | String types such as VARCHAR and STRING

POLYGON | String types such as VARCHAR and STRING

DATE | DATE

TIME | String types such as VARCHAR and STRING

TIMESTMP | DATETIME or TIMESTAMP



</div>





<div class="lake-content" typography="classic"><h2 id="K7MHB" style="font-size: 24px; line-height: 32px; margin: 21px 0 5px 0"><span class="ne-text">Mappings between data types in Havenask and data types in ApsaraDB RDS</span></h2>



Data type in Havenask | Data type in ApsaraDB RDS

-- | --

TEXT | String types such as VARCHAR

STRING | String types such as VARCHAR

INT8 | TINYINT for a single value and string types such as VARCHAR and STRING for multiple values, which are separated with "\x1D"('^]').

UINT8 | TINYINT for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

INT16 | TINYINT or SMALLINT for a single value and string types such as VARCHAR and STRING for multiple values, which are separated with "\x1D"('^]').

INT16 | TINYINT or SMALLINT for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

INT16 | TINYINT or SMALLINT for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

UINT32 | TINYINT, SMALLINT or INTEGER for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

INT64 | TINYINT, SMALLINT, INTEGER, or BIGINT for a single value and string types such as VARCHAR and STRING for multiple values, which are separated with "\x1D"('^]').

UINT64 | TINYINT, SMALLINT, INTEGER, or BIGINT for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

FLOAT | FLOAT, NUMERIC, or INTEGER within the FLOAT range for a single value and string types such as VARCHAR and STRING for multiple value ranges, which are separated with "\x1D"('^]').

DOUBLE | DOUBLE, NUMERIC, FLOAT, or INTEGER for a single value and string types such as VARCHAR and STRING for multiple values, which are separated with "\x1D"('^]').

LOCATION | String types such as VARCHAR and STRING

LINE | String types such as VARCHAR and STRING

POLYGON | String types such as VARCHAR and STRING

DATE | DATE

TIME | TIME

TIMESTMP | DATETIME or TIMESTAMP



</div>