#Leaps Configuration

In leaps everything is set in a single configuration file in JSON format. The way it works is any value missing from the config file is set to the defaults. For a quick look at some examples check out the ./config directory in the release packages.

To get this page started here's the default settings for all configuration fields:

```JavaScript
{
        "curator": {
                "storage": {
                        "type": "memory",
                        "name": "",
                        "store_directory": "",
                        "sql": {
                                "dsn": "",
                                "db_table": {
                                        "table": "leaps_documents",
                                        "id_column": "ID",
                                        "title_column": "TITLE",
                                        "description_column": "DESCRIPTION",
                                        "type_column": "TYPE",
                                        "content_column": "CONTENT"
                                }
                        }
                },
                "binder": {
                        "flush_period_ms": 500,
                        "retention_period_s": 60,
                        "kick_period_ms": 5
                },
                "logger": {
                        "level": 2,
                        "output_path": ""
                },
                "authenticator": {
                        "type": "none"
                }
        },
        "http_server": {
                "url": {
                        "static_path": "/leaps",
                        "socket_path": "/leaps/socket",
                        "address": ":8080"
                },
                "www_dir": "",
                "binder": {
                        "bind_send_timeout_ms": 10
                }
        },
        "stats_server": {
                "static_path": "/",
                "stats_path": "/leapstats",
                "address": ":4040",
                "www_dir": "",
                "stat_timeout_ms": 200,
                "request_timeout_s": 10
        }
}
```

And now here is each configuration entry in more detail:

###curator
The 'curator' section contains the configuration for all core components of leaps

```
curator.storage
```
Determines how documents should be obtained and retained.
```
curator.storage.type
```
The type of the storage solution, options are currently: memory, file, mysql, sqlite3 and postgres.
```
curator.storage.name
```
Currently unused.
```
curator.storage.store_directory
```
When using 'file' storage this is the directory to store those files within.
```
curator.storage.sql
```
When using an SQL database (mysql, sqlite3, postgres) this contains the options for that database.
```
curator.storage.sql.dsn
```
The DSN (data source name) of the SQL source.
```
curator.storage.sql.db_table
```
The table and layout to use with the SQL database.
```
curator.storage.sql.db_table.table
curator.storage.sql.db_table.id_column
curator.storage.sql.db_table.title_column
curator.storage.sql.db_table.description_column
curator.storage.sql.db_table.type_column
curator.storage.sql.db_table.content_column
```
These are the table and column names that leaps should use when storing and reading documents.

//TODO: More config entries

###http_server
The 'http_server' section contains configuration for the HTTP endpoints allowing clients to connect to the inner workings of leaps.
```
http_server.url
```
Settings for the HTTP endpoints to listen to.
```
http_server.url.static_path
```
The url endpoint to serve static files at.
```
http_server.url.socket_path
```
The url endpoint to serve websockets at.
```
http_server.url.address
```
The address to bind the service to.
```
http_server.www_dir
```
The directory to search for static files.
```
http_server.binder.bind_send_timeout_ms
```
A timeout for internal queries in milliseconds.

###stats_server
The 'stats_server' section contains configuration for the statistics counting, and exposing through HTTP, of leaps.
```
stats_server.static_path
```
The url path to serve static files at.
```
stats_server.stats_path
```
The url path to serve JSON formatted statistics at.
```
stats_server.address
```
The address to bind to for leaps statistics (this should be a different port to the main service).
```
stats_server.www_dir
```
The directory to search for static files.
```
stats_server.stat_timeout_ms
```
A timeout for waiting for a stats response from the internal process.
```
stats_server.request_timeout_s
```
A general HTTP request timeout.
