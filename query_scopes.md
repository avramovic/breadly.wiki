## Query scopes

Browse, edit and delete endpoints (see [bread](bread)) can query database tables by following criteria:

* where
* orWhere
* whereIn
* orWhereIn
* whereNotIn
* orWhereNotIn
* whereNull
* orWhereNotNull
* orderBy

If you want to display, let's say, only `tasks` which are completed, you may hit the following URI:

`/api/tasks/browse?where[done]=1`

Similarly, if you want to delete tasks which as more than 10 votes, you can hit the following URI:

`/api/tasks/delete?where[votes]=>,10`

If you want to display only tasks with ID 1, 3 and 5, and only those which are not completed, you can hit the followinfg URI:

`/api/tasks/browse?whereIn[id]=1,3,5&where[done]=0`

Note that while you can combine multiple scopes with multiple columns, you can't have two scopes on the same column, so this is NOT allowed:

`/api/tasks/browse?where[count]=>,5&where[count]=<,10`

If you need something like this, you can use whereRaw like this:

`/api/tasks/delete?whereRaw=count > 5 and count < 10`

Note that this passes raw query to your DB and you need to be extra careful not to mess something up. In other words, do not use whereRaw unless you really know what you are doing.

## Ordering results

By default, rows are sorted as they are entered. You can change this by using `orderBy` parameter:

`/api/tasks/browse?where[done]=0&orderBy[created_at]=desc`

`asc` and `desc` will flip the order of sorting.

## Limiting results

Note that regular database tables can have millions of rows within them, so you usually do not want to return all of them, as it can be slow and it can degrade performance of both your server and your mobile app. Use `skip` and `take` to limit:

`/api/tasks/browse?where[done]=0&skip=5&take=15`

This would skip first 5 entries in the table, then return following 15.
