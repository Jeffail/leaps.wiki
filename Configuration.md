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
			"kick_period_ms": 5,
			"close_inactivity_period_s": 300,
			"transform_model": {
				"max_document_size": 50000000,
				"max_transform_length": 50000
			}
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
		"static_path": "/leaps",
		"socket_path": "/leaps/socket",
		"address": "localhost:8080",
		"www_dir": "",
		"binder": {
			"bind_send_timeout_ms": 10
		}
	},
	"stats_server": {
		"static_path": "/",
		"stats_path": "/leapstats",
		"address": "localhost:4040",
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
The type of the storage solution, options are currently: memory, file, mysql and postgres.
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
When using an SQL database (mysql, postgres) this contains the options for that database.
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
```
curator.binder
```
Some config options for setting internal behaviour of a leaps binder, which is a broker for clients connected to a single document.
```
curator.binder.flush_period_ms
```
The period of time, in milliseconds, at which to 'flush' a document while it is being live edited. A flush consists of loading the document in memory, applying all unapplied transforms, and storing the document.
```
curator.binder.retention_period_s
```
The period of time, in seconds, for which old and applied transforms should be retained by the model. The higher this value the more transforms will be held in memory.
```
curator.binder.kick_period_ms
```
The period of time, in milliseconds, for which a model should be willing to wait for a client to accept a message. Keep this low to avoid locking up the model.
```
curator.binder.close_inactivity_period_s
```
The period of time, in seconds, for which a document model should remain in memory without an active client attached.

You should note that keeping the document model open without active clients actually has a very low memory footprint, since transforms are only kept in memory for as long as 'retention_period_s', and the document content itself isn't kept in memory at all. Therefore, even though closing document models is safe, it isn't quite as important to have them shutdown as you may originally be inclined to believe.
```
curator.binder.transform_model
```
More configuration options specifically for the core transform model.
```
curator.binder.transform_model.max_document_size
```
The maximum size, in bytes, that the document content should consume before further additions are not permitted.
```
curator.binder.transform_model.max_transform_length
```
The maximum size, in bytes, that a single transform should be permitted to carry. Transforms exceeding this value will be discarded and an error returned to the sending client.
```
curator.logger
```
The configuration options for the leaps logging system.
```
curator.logger.level
```
The maximum priority level of which log events should be emitted. Values can be as follows:
```
0 - Only log errors
1 - Log warnings and errors
2 - Log general information, warnings and errors
3 - Log every event, even minor ones
```
```
curator.logger.output_path
```
Currently not implemented.
```
curator.authenticator
```
Configuration options for an authentication system within leaps, for validating that a user is able to access, or create, a document.
```
curator.authenticator.type
```
The type of the authentication system. This is yet to be implemented.

###http_server
The 'http_server' section contains configuration for the HTTP endpoints allowing clients to connect to the inner workings of leaps.
```
http_server.static_path
```
The url endpoint to serve static files at.
```
http_server.socket_path
```
The url endpoint to serve websockets at.
```
http_server.address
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
