Leaps Configuration
===================

In leaps everything is set in a single configuration file in either JSON or YAML format. For a quick look at some examples check out the `./config` directory in the release packages, or to generate a new file with all default values you can run leaps with the `--print-yaml` or `--print-json` flags.

When running leaps you can specify the location of the configuration file with the flag `-c`. If, however, you omit this flag then leaps will search for a config file and use the first it finds from the following list of candidates:

- `<PATH_OF_BINARY>/../config.yaml`
- `<PATH_OF_BINARY>/../config/leaps.yaml`
- `<PATH_OF_BINARY>/../config.json`
- `<PATH_OF_BINARY>/../config/leaps.json`
- `<WORKING_DIRECTORY>/leaps.yaml`
- `<WORKING_DIRECTORY>/leaps.json`
- `/etc/leaps.yaml`
- `/etc/leaps.json`
- `/etc/leaps/config.yaml`
- `/etc/leaps/config.json`

**NOTE:** <PATH_OF_BINARY> in this case is the directory the binary `leaps` is stored in, we search for config files from the parent of this directory (since we assume the directory itself is the `bin` folder).

Here is the default settings for all configuration fields in YAML format:

```YAML
num_processes: 8
logger:
  prefix: '[service]'
  log_level: INFO
  add_timestamp: true
stats:
  job_buffer: 100
  prefix: service
  retain_internal: true
  push_interval_ms: 1000
riemann:
  address: ""
  job_buffer: 100
storage:
  type: memory
  name: ""
  store_directory: ""
  sql:
    dsn: ""
    db_table:
      table: leaps_documents
      id_column: ID
      content_column: CONTENT
authenticator:
  type: none
  allow_creation: true
  redis_config:
    url: :6379
    password: ""
    pool_idle_s: 240
    pool_max_idle: 3
  file_config:
    share_path: ""
    path: ""
    show_hidden: false
    refresh_period_s: 10
curator:
  binder:
    flush_period_ms: 500
    retention_period_s: 60
    kick_period_ms: 200
    close_inactivity_period_s: 300
    transform_model:
      max_document_size: 50000000
      max_transform_length: 50000
http_server:
  static_path: /leaps
  socket_path: /leaps/socket
  address: localhost:8080
  www_dir: ""
  binder:
    bind_send_timeout_ms: 100
  ssl:
    enabled: false
    certificate_path: ""
    private_key_path: ""
  basic_auth:
    enabled: false
    htpasswd_path: ""
admin_server:
  path: /admin
  address: ""
  www_dir: ""
  ssl:
    enabled: false
    certificate_path: ""
    private_key_path: ""
  basic_auth:
    enabled: false
    htpasswd_path: ""
  request_timeout_s: 10
stats_server:
  static_path: /
  stats_path: /stats
  address: localhost:4040
  www_dir: ""
  stat_timeout_ms: 200
  request_timeout_s: 10
```

Here is the breakdown of each section:

#### `num_processes`
Simply the number of threads the service should run across. If you are not sure then it is best to leave this at 1.

## Logger
The configuration options for the leaps logging system.

#### `logger.prefix`
A prefix for each log event, to distinguish it from other services.

#### `logger.level`
The maximum priority level of which log events should be emitted. Values can be one of the following:
- **FATAL**
- **ERROR**
- **WARN**
- **INFO**
- **DEBUG**
- **TRACE**
- **ALL**

#### `logger.add_timestamp`
A true/false value indicating whether timestamps should be prepended to log entries.

## Stats
The configuration options for the leaps stats system. Stats are recorded throughout the leaps service, and it is up to you whether these stats are pushed out into other services, retained internally, or discarded. If you configure a metrics/event logging service (riemann, for example) then stats are automatically dispatched to those services.

#### `stats.job_buffer`
The maximum number of internal stats jobs to buffer. This value can be ignored as it is used for more advanced performance tweaking.

#### `stats.prefix`
The prefix to use for all stats recording to distinguish them from other services.

#### `stats.retain_internal`
When you configure leaps to use an external metric/event aggregation service (such as Riemann) the stats collected will automatically be forwarded to those services. Leaps, however, also allows you to retain and aggregate those stats internally. These internally tracked satistics can be accessed through the `stats_server`, the configuration of which is outlined below.

#### `stats.push_interval_ms`
Choose how often, in milliseconds, statistics should be pushed out to any metric/event logging platforms that are configured.

## Riemann
Both statistics and log events can be dispatched to a Riemann service when the address is provided below. Statistics/metrics are sent as events with the tag "stat".

#### `riemann.address`
The address (host:port) of the Riemann service to connect to.

#### `riemann.job_buffer`
The maximum number of internal dispatch jobs to buffer. This value can be ignored as it is used for more advanced performance tweaking.

## Storage
Determines how documents should be obtained and retained.

#### `storage.type`
The type of the storage solution, options are currently: **memory**, **file**, **mysql** and **postgres**.

#### `storage.name`
Currently unused.

#### `storage.store_directory`
When using **file** storage this is the directory to store those files within.

#### `storage.sql`
When using an SQL database **mysql** or **postgres** this contains the options for that database.

#### `storage.sql.dsn`
The DSN (data source name) of the SQL source.

#### `storage.sql.db_table`
The table and layout to use with the SQL database.

```
storage.sql.db_table.table
storage.sql.db_table.id_column
storage.sql.db_table.content_column
```
These are the table and column names that leaps should use when storing and reading documents.

## Authenticator
Configuration options for an authentication system within leaps, for validating that a user is able to access or create a document.

#### `authenticator.type`
The type of the authentication system, currently supports either **none** or **redis**. For more information about these options refer to the Service page.

#### `authenticator.allow_creation`
Set whether clients should be able to create documents as well as edit them. Chances are if you have a robust system it will be another service that is in charge of document creation.

#### `authenticator.redis_config.url`
The address of a redis service to use, only used if `type` set to `redis`.

## Curator
The configuration for the core components of leaps

#### `curator.binder`
Some config options for setting internal behaviour of a leaps binder, which is a broker for clients connected to a single document.

#### `curator.binder.flush_period_ms`
The period of time, in milliseconds, at which to 'flush' a document while it is being live edited. A flush consists of loading the document in memory, applying all unapplied transforms, and storing the document.

#### `curator.binder.retention_period_s`
The period of time, in seconds, for which old and applied transforms should be retained by the model. The higher this value the more transforms will be held in memory.

#### `curator.binder.kick_period_ms`
The period of time, in milliseconds, for which a model should be willing to wait for a client to accept a message. This value should be left alone unless you know what you are doing.

#### `curator.binder.close_inactivity_period_s`
The period of time, in seconds, for which a document model should remain in memory without an active client attached.

You should note that keeping the document model open without active clients actually has a very low memory footprint, since transforms are only kept in memory for as long as **retention_period_s**, and the document content itself is not kept in memory at all. Therefore, even though closing document models is safe, it is not quite as important to have them shutdown as you may originally be inclined to believe.

#### `curator.binder.transform_model.max_document_size`
The maximum size, in bytes, that the document content should consume before further additions are not permitted.

#### `curator.binder.transform_model.max_transform_length`
The maximum size, in bytes, that a single transform should be permitted to carry. Transforms exceeding this value will be discarded and an error returned to the sending client.

## HTTP Server
The `http_server` section contains configuration for the HTTP endpoints allowing clients to connect to the inner workings of leaps.

#### `http_server.static_path`
The url endpoint to serve static files at.

#### `http_server.socket_path`
The url endpoint to serve websockets at.

#### `http_server.address`
The address to bind the service to.

#### `http_server.www_dir`
The directory to search for static files.

**NOTE:** If this path is relative then **the path will be resolved from the directory of the binary file**.

#### `http_server.binder.bind_send_timeout_ms`
A timeout for internal queries in milliseconds.

#### `http_server.ssl`
A section determining whether SSL should be used for web requests, this covers both websockets and static file serving.

**NOTE**: This is considered a niche feature since it is assumed that leaps would normally reside behind a reverse proxy that mandates auth and encryption as required. If these options do not support your use case then please get in touch.

#### `http_server.ssl.enabled`
Whether to enable SSL, if set true then you must provide valid paths for the next two fields. When SSL is enabled it is enforced, and requests not over SSL are rejected.

#### `http_server.ssl.certificate_path`
The path of your certificate file.

**NOTE:** If this path is relative then **the path will be resolved from the directory of the binary file**.

#### `http_server.ssl.private_key_path`
The path of your private key.

**NOTE:** If this path is relative then **the path will be resolved from the directory of the binary file**.

#### `http_server.basic_auth`
A section determining whether basic auth should be mandated for both websocket and static file requests.

**NOTE**: This is considered a niche feature since it is assumed that leaps would normally reside behind a reverse proxy that mandates auth and encryption as required. If these options do not support your use case then please get in touch.

#### `http_server.basic_auth.enabled`
Set to true to enforce that all connecting clients are authenticated. This is basic auth, with passwords transfered as plain text, therefore it is recommended that you combine this option with SSL.

#### `http_server.basic_auth.htpasswd_path`
The path to a htpasswd file containing the user credentials of all clients of your leaps service. Currently only bcrypt and SHA1 hashes are supported.

**NOTE:** If this path is relative then **the path will be resolved from the directory of the binary file**.

## Admin Server
Leaps has the option to expose a server with some administrative endpoints for performing actions such as kicking users and getting full lists of all connected users per open document. The `admin_server` section contains configuration for this optional server.

**WARNING:** These endpoints should not be exposed to end users of the service.

#### `admin_server.path`
The root path to service administrative endpoints from. For example, with the `.path` value `/admin` the endpoint `/kick_user` will become `/admin/kick_user`.

#### `admin_server.address`
The address to bind the service to. Be careful not to expose this server to remote clients.

#### `admin_server.www_dir`
The directory to search for static files, this is useful if you wish to write your own admin dashboard website.

**NOTE:** If this path is relative then **the path will be resolved from the directory of the binary file**.

#### `admin_server.ssl`
A section determining whether SSL should be used for web requests.

#### `admin_server.ssl.enabled`
Whether to enable SSL, if set true then you must provide valid paths for the next two fields. When SSL is enabled it is enforced, and requests not over SSL are rejected.

#### `admin_server.ssl.certificate_path`
The path of your certificate file.

**NOTE:** If this path is relative then **the path will be resolved from the directory of the binary file**.

#### `admin_server.ssl.private_key_path`
The path of your private key.

**NOTE:** If this path is relative then **the path will be resolved from the directory of the binary file**.

#### `admin_server.basic_auth`
A section determining whether basic auth should be mandated for both websocket and static file requests.

#### `admin_server.basic_auth.enabled`
Set to true to enforce that all connecting clients are authenticated. This is basic auth, with passwords transfered as plain text, therefore it is recommended that you combine this option with SSL.

#### `admin_server.basic_auth.htpasswd_path`
The path to a htpasswd file containing the user credentials of all clients of your leaps service. Currently only SHA1 hashes are supported.

**NOTE:** If this path is relative then **the path will be resolved from the directory of the binary file**.

#### `admin_server.request_timeout_s`
A general HTTP request timeout.

## Stats Server
The `stats_server` section contains configuration for the HTTP server used to expose internally collected leaps statistics. If you have set `stats.retain_internal` to `false` then this service will have nothing to expose.

#### `stats_server.static_path`
The url path to serve static files at. Use this for hosting your own custom statistics dashboards.

#### `stats_server.stats_path`
The url path to serve JSON formatted statistics at. This is the actual endpoint for getting a live summary of leaps metrics.

#### `stats_server.address`
The address to bind to for leaps statistics (this should be a different port to the main service).

#### `stats_server.www_dir`
The directory to search for static files. Use this for hosting your own custom statistics dashboards, an example can be found in `./static/stats`.

**NOTE:** If this path is relative then **the path will be resolved from the directory of the binary file**.

#### `stats_server.stat_timeout_ms`
A timeout for waiting for a stats response from the internal process.

#### `stats_server.request_timeout_s`
A general HTTP request timeout.
