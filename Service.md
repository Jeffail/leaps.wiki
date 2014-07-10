#Leaps Service

The core functionality of leaps is implemented as a stand alone web service written in Golang. It currently runs on Windows (32/64bit), Linux (32/64bit, ARM) and OSX (64bit). There is no need to install any prerequisites to get started with leaps, there's nothing stopping you from simply downloading the binary and running it.

The only argument that leaps expects is a path to an optional config file, without this argument leaps will simply use all default settings. Example config files can be found in the release packages under ./config.

For a more in depth run down of the configuration options available check out [[the configuration page, here|Configuration]].

For more information on how leaps works and how to use it read on.

##What leaps does

Leaps is designed to both be capable of elegantly dropping into your existing platform, or to simply become a standalone platform of its own. Let's start by taking a simple look at what leaps does:

STORAGE <--> LEAPS(-DOCUMENTS- <----> TRANSFORM MODEL <----> -WEB SOCKET CONNECTIONS-) <-->  INTERNET

(TODO: Draw a nice diagram)

The core behaviour of leaps is that it handles clients through websocket connections and accesses, edits and updates documents that are held in some sort of storage solution. Running leaps without a config file (using default values for everything) will result in all documents being kept in memory.

This set up will work just fine as long as the clients on your web page connect to the URL of the leaps service (by default it listens at ws://localhost:8080/leaps/socket).

Keeping documents in memory, however, will very quickly consume your resources. It also means documents are lost if the service is restarted, so we obviously want to use a more robust storage solution. Luckily, using any of the currently supported storage solutions can be done with simple configuration changes.

##Storage

Here is a list of all currently supported storage options and how to configure them.

- ###Files
	Leaps will happily store documents in basic files. To configure this you specify 'file' as the type and simply give a directory path to place the documents in like so:
	```JavaScript
	{
			"curator": {
					"storage": {
							"type": "file",
							"store_directory": "./test"
					}
			}
	}
	```

- ###SQL
	To use an SQL service as your storage solution you specify the type (e.g. mysql, postgres, etc), and then you need to provide a DSN (data source name) to the database and the table name and column names for the documents to be stored under. The following examples show the default 'db_table' values, so if your database is set up this way you can actually leave them out.

- ###MYSQL Example
	```JavaScript
	{
		"curator": {
			"storage": {
				"type": "mysql",
				"sql": {
					"dsn": "leapsuser:leapspass@tcp(localhost:3306)/leaps",
					"db_table": {
						"table": "leaps_documents",
						"id_column": "ID",
						"title_column": "TITLE",
						"description_column": "DESCRIPTION",
						"type_column": "TYPE",
						"content_column": "CONTENT"
					}
				}
			}
		}
	}
	```

- ###PostgreSQL Example
	Using default db_table values
	```JavaScript
	{
		"curator": {
			"storage": {
				"type": "postgres",
				"sql": {
					"dsn": "postgres://leapsuser:leapspass@localhost:5432/leaps?sslmode=disable",
				}
			}
		}
	}
	```

##Serving Static Files

Leaps will assume that your static web files are being served elsewhere (this is recommended), however, leaps is capable of serving basic web pages itself. If your intention is to have a quick and simple deployment this can be a good option.

To have leaps serve your files you simply choose an endpoint to serve the static files from and the directory to search within, here's an example:

```JavaScript
{
        "http_server": {
                "url": {
                        "static_path": "/",
                        "socket_path": "/socket",
                        "address": ":8080"
                },
                "www_dir": "./static/example"
        }
}
```

In this example we serve all of our static files at '/', and look for these files within './static/example', whilst still serving our websocket connections at '/socket'.

##Logging

Leaps currently only sends log events to stdout. Leaps supports four log levels:
```
0 - Only log errors
1 - Log warnings and errors
2 - Log general information, warnings and errors
3 - Log every event, even minor ones
```

To set the level the config option is:

```JavaScript
{
        "curator": {
                "logger": {
                        "level": 2
                }
        }
}
```

Here we set it to level 2 (info), which is also the default value.

##Statistics Page

Sometimes log events aren't enough to easily observe the performance and behaviour of your service, some internal events within leaps are tracked as statistics. To view the statistics leaps is designed to return a JSON structure of them through an HTTP GET request. The endpoint for the request is configured, and should always be hosted at a different port to the main service.

Since the unformatted JSON itself isn't particularly readable there is a webpage written for you that presents and continuously polls for updated stats. These static web files can be found in ./static/stats, and to get leaps to host these files there is another config entry for the static file endpoint and its target directory. Here's an example:

```JavaScript
{
        "stats_server": {
                "static_path": "/",
                "stats_path": "/leapstats",
                "address": ":4040",
                "www_dir": "./static/stats"
        }
}
```

This config uses the provided stats page at ./static/stats, to use this page you should set 'stats_path' to '/leapstats'. With this configuration you can view the stats page at http://localhost:4040.
