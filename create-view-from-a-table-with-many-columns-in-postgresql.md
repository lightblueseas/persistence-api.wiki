Follow the instructions from [this blog](https://www.javabullets.com/calling-database-views-from-spring-data-jpa/)

Then select the column names
SELECT column_name
FROM information_schema.columns
WHERE table_schema = 'your_schema'
  AND table_name   = 'your_table'

That's it