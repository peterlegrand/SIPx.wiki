SELECT 
	 DDTables.TableId
	, DataDictionaryColumnTypes.ColumnTypeId
	, sys.columns.Name ColumnName
	, Sys.Columns.max_length ColumnLength
	, Sys.Columns.precision ColumnPrecision
	, Sys.Columns.scale ColumnPrecision
	, Sys.Columns.is_nullable IsNullable
	, Sys.Columns.is_identity IsIdentity
	, Sys.Columns.is_computed IsComputed
	, Sys.Tables.Name + '-'+ Sys.columns.name 
	, DataDictionaryColumnTypes.ColumnTypeName
FROM Sys.Tables JOIN sys.columns ON Sys.Tables.object_id = sys.columns.object_id  
LEFT JOIN (SELECT TableName, TableId FROM DataDictionaryTables) DDTables ON DDTables.TableName = sys.tables.Name
LEFT JOIN DataDictionaryColumnTypes ON Sys.columns.system_type_id = DataDictionaryColumnTypes.MicrosoftId 
WHERE Sys.Tables.Name + Sys.columns.name NOT IN(
SELECT DataDictionaryTables.TableName + ColumnName FROM DataDictionaryTables JOIN DataDictionaryColumns ON DataDictionaryTables.TableId = DataDictionaryColumns.TableId
)
ORDER BY Sys.Tables.Name + '-'+ Sys.columns.name 