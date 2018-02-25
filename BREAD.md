BREAD stands for Browse/Read/Edit/Add/Delete. These are the actions you can perform on any table in your database. 

## Browse

Browse is used to display a list of rows from a table you are reading:

`GET /api/<table>/browse`

By default, authenticated users can browse their own entries only (if the table has `user_id` column). They will need to have `browse` permission to browse all the entries of the table.

You can use [query scopes](query_scopes) to filter out results you want to be returned.

## Read

Read is used to display a single rows from a table you are reading. 

`GET /api/<table>/read/<id>`

It is basically the same as "browse" action, except it is used to return only one row. It's existence revolves around the idea that you might want to display more information a single item than when you are displaying more of them. You can also have separate permissions for reading and browsing.

&lt;id&gt; can be numeric ID or [guid](guid)

## Edit

Edit is used to update one or multiple rows at once.

`POST /api/<table>/edit`

By default, authenticated users can edit their own entries only (if the table has `user_id` column). They will need to have `edit` permission to edit all the entries of the table.

You can use [query scopes](query_scopes) to filter out results you want to be edited.

Your POST fields must have same names as your table columns, and appropriate values, which you can [validate](validation).

## Add

Add is used to update add new row into the table.

`POST /api/<table>/edit`

By default, authenticated users can edit their new entries only if they have `add` permission for the table. If the BREAD is configured that anyone can add entries then even non-registered users can add entries. If the table has `user_id` column, it will be automatically filled with current user's ID.

Your POST fields must have same names as your table columns, and appropriate values, which you can [validate](validation).

## Delete

Delete is used to delete one or multiple rows at once.

`POST /api/<table>/delete`

By default, authenticated users can delete their own entries only (if the table has `user_id` column). They will need to have `delete` permission to delete all the entries of the table.

If the table has `deleted_at` timestamp column, deleting it will not physically delete the row from the table, it will only fill this column with current timestamp, which in turn will exclude those rows from browsing/reading. 

You can use [query scopes](query_scopes) to filter out results you want to be deleted.

### Force delete

To actually delete the soft deleted rows (in a table with `deleted_at` column), you'll have to post your query to the following endpoint:

`POST /api/<table>/delete/force`

It behaves exactly the same as the delete endpoint described above.
