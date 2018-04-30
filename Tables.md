When creating tables please follow this convention for table names:

1. snake_case
1. lowercase
1. english language
1. plural


**Good**:

* tasks
* products
* images
* user_photos
* properties
* categories
* locations

**Bad**:

* user_info
* Location
* AccountPermissions
* product_table
* user_photo
* informazione
* podaci

## Foreign keys

Foreign keys are always constructed as **singular(table_name) + "_id"**. For example, if you are referencing a row  from `users` table, foreign key column name will be `user_id`