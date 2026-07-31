https://www.getdbt.com/blog/what-exactly-is-dbt
- dbt has two components: a compiler and a runner
- Users write dbt code in their text editor of choice and then invoke dbt from the command line.
- dbt compiles all code into raw SQL and executes that code against the configured data warehouse
- **materialization**: the strategy by which a data model is built in the warehouse. Models are materialized into views and tables


# Local Installs Needed: 

Core requirements
1. **Python** – dbt requires a supported Python version (check dbt's current compatibility matrix, generally Python 3.9–3.12 depending on dbt-core version).
2. **pip** (comes with Python) – for installing packages.
3. **A virtual environment tool** – venv (built into Python), virtualenv, or conda. Strongly recommended so dbt's dependencies don't conflict with other Python projects.
4. **dbt-core** – the core dbt framework:
   `pip install dbt-core`
5. **dbt-redshift adapter** – the Redshift-specific adapter (installing this also pulls in _dbt-core_ and the underlying Redshift connector, typically _redshift_connector_):
   `pip install dbt-redshift`