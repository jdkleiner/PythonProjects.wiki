https://www.getdbt.com/blog/what-exactly-is-dbt
- dbt has two components: a compiler and a runner
- Users write dbt code in their text editor of choice and then invoke dbt from the command line.
- dbt compiles all code into raw SQL and executes that code against the configured data warehouse
- **materialization**: the strategy by which a data model is built in the warehouse. Models are materialized into views and tables


# Local Installs Needed: 

* Core requirements
   1. **Python** – dbt requires a supported Python version (check dbt's current compatibility matrix, generally Python 3.9–3.12 depending on dbt-core version).
   2. **pip** (comes with Python) – for installing packages.
   3. **A virtual environment tool** – venv (built into Python), virtualenv, or conda. Strongly recommended so dbt's dependencies don't conflict with other Python projects.
   4. **dbt-core** – the core dbt framework:
   `pip install dbt-core`
   5. **dbt-redshift adapter** – the Redshift-specific adapter (installing this also pulls in _dbt-core_ and the underlying Redshift connector, typically _redshift_connector_):
   `pip install dbt-redshift`
* Supporting/optional but commonly needed
   1. **AWS CLI** – useful for configuring credentials, testing connectivity, and especially if you're authenticating to Redshift Serverless via IAM roles/temporary credentials rather than a static username/password.
   2. **Git** – for version-controlling your dbt project (not strictly required to run dbt, but standard practice).
   3. **A code editor** – VS Code is the most common choice, often paired with the community dbt Power User extension for syntax highlighting, model previews, lineage, etc.
   4. **Network access/VPC connectivity** – not "software," but make sure your machine (or a bastion/VPN) can reach the Redshift Serverless endpoint — security groups and workgroup network settings need to allow the connection.
* Configuration (not installs, but required)
   1. A profiles.yml file (usually in ~/.dbt/) with a Redshift target block specifying host, port (5439 default), database, user/password or IAM auth method, and schema.
   2. IAM permissions if using IAM-based auth (e.g., GetClusterCredentials-style permissions apply to provisioned clusters; for Serverless you'd typically use redshift-serverless:GetCredentials or standard database credentials).



