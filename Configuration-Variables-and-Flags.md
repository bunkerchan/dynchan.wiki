### Database
* **`DYNCHAN_DATABASE_DIALECT`** (`string`)
  * *Values*:
    * `"mysql"`
    * `"sqlite3"`
    * `"mssql"`
    * `"postgres"`
  * *Default*: `"sqlite3"`
  * *Description*: Relational SQL database dialect to utilize for the Dynchan database connection.

* **`DYNCHAN_DATABASE_CONNECTION`** (`string`)
  * *Formats*:
    * `<driver>://<username>:<password>@<server-address>:<server-port>/<db-name>` (Generic MySQL, MSSQL, PostgreSQL)
    * `<username>:<password>@<server-address>:<server-port>/<db-name>` (Generic MySQL, MSSQL, PostgreSQL)
    * `sqlite3://<file-path>` (SQLite3)
    * `<file-path>` (SQLite3)
  * *Example*: `"mysql://user:password@tcp(127.0.0.1:3306)/hello"`
  * *Default*: `"dynchan2.sqlite"`
  * *Description*: Relational SQL database connection string in the Golang SQL dial connection string format for the Dynchan database connection.
  * *Note*: For __MySQL__ connections, ensure the `?parseTime=true` parameter is included
    with your connection string. See https://github.com/Go-SQL-Driver/MySQL/issues/9

* **`DYNCHAN_DATABASE_RETRIES`** (`uint8`)
  * *Default*: `5`
  * *Description*: Maximum number of relational SQL database connection retry attempts when encountering connection failures.

* **`DYNCHAN_DATABASE_RETRY_DURATION`** (`time.Duration`)
  * *Default*: `5s` (5 seconds)
  * *Examples*:
    * `5m` (5 minutes)
    * `1h` (1 hour)
    * `30s` (30 seconds)
  * *Description*: Sleep duration between relational SQL database connection retry attempts when encountering connection failures.