---
ai-generated: Claude Sonnet 4.5
work-in-progress: 2025-10-05
---
# sq

> Swiss-army knife for data wrangling: query, join, and transform data across databases, CSV, JSON, Excel, and more.
> More information: <https://sq.io>.

- Add a data source (creates a handle like @file_json):

`sq add "postgres://$PGUSER:$PGPASSWORD@$PGHOST:$PGPORT/$PGDATABASE"`

`sq add {{path/to/data.json}}`
`sq add {{path/to/data.csv}}`

- List all added sources:

`sq ls`

- Inspect source metadata (schema, tables, columns):

`# Note that {{json}} or {{csv}} files have a 'default' table with the name {{.data}}`
`sq inspect @{{source_handle}}`

- Query a source using SLQ (sq's query language):

`sq '@{{source_handle}} | .{{table}} | .{{column1}}, .{{column2}}'`

- Join data from two different sources:

`sq '@{{source1.table:alias1}} | join(@{{source2.table:alias2}, .{{common_field}})'`

- Import Excel data into a `sqlite3` table:

`sq '@{{excel_file}}.{{sheet_name}}' --insert @{{sqllite3_db}}.{{table_name}}`

- Export query results to CSV:

`sq '@{{source_handle}} | .{{table}}' --csv --output {{file.csv}}`

- Query using SQL:

`sq sql '{{SELECT * FROM table WHERE condition}}'`
