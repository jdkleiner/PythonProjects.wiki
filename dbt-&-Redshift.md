https://www.getdbt.com/blog/what-exactly-is-dbt
- dbt has two components: a compiler and a runner
- Users write dbt code in their text editor of choice and then invoke dbt from the command line.
- dbt compiles all code into raw SQL and executes that code against the configured data warehouse
- **materialization**: the strategy by which a data model is built in the warehouse. Models are materialized into views and tables
