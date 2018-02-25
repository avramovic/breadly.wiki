If a table has a `guid` column, it will be automatically filled with a new guid (globally unique identifier) each time you add a new entry to the table.

You can reference rows by either numeric ID or guid when reading table data.

GUIDs are a good way to [hide](hiding_columns) your auto-incrementing IDs and stop potentially malicious users to read all your data by making a script which would traverse all entries from 1 to N