Leaps Service
=============

The core functionality of leaps is implemented as a stand alone web service written in Golang. It currently runs on Windows (32/64bit), Linux (32/64bit, ARM) and OSX (64bit). There is no need to install any prerequisites to get started with leaps, there's nothing stopping you from simply downloading the binary and running it.

The only argument that leaps expects is a path to an optional config file, without this argument leaps will simply use all default settings. Example config files can be found in the release packages under ./config.

For a more in depth run down of the configuration options available check out [[the configuration page, here|Configuration]].

For more information on how leaps works and how to use it read on.

## What leaps does

Leaps is designed to both be capable of elegantly dropping into your existing platform, or to simply become a standalone platform of its own. Let's start by taking a simple look at what leaps does:

[[images/leapschart.png]]

The core behaviour of leaps is that it serves clients through websocket connections and on the other end it accesses, edits and updates documents that are held in some sort of storage solution. This diagram shows the various components of leaps that may expect to interact with the outside world, at the top is where it accesses your internal server, the bottom is where it connects to users.

A greyed out component is optional, and without configuration will remain pretty much dormant. The document storage component will simply keep documents in memory if it isn't configured otherwise.

Keeping documents in memory, however, will very quickly consume your resources. It also means documents are lost if the service is restarted, so we obviously want to use a more robust storage solution if possible. Using any of the currently supported storage solutions can be done with simple configuration changes.

## Storage

Here is a list of all currently supported storage options and how to configure them.

### Files

Leaps will happily share from your local filesystem. To configure this you specify 'file' as the type and simply give a directory path to the target directory:

```YAML
storage:
  type: file
  store_directory: ./test
```

A user may connect and edit any files within the chosen directory by connecting to the relative file path. If you only wish to share a single file then the `store_directory` may instead point to that file.

### SQL

To use an SQL service as your storage solution you specify the type (e.g. mysql, postgres, etc), and then you need to provide a DSN (data source name) to the database and the table name and column names for the documents to be stored under. The following examples show the default 'db_table' values, so if your database is set up this way you can actually leave them out.

### MYSQL Example

```YAML
storage:
  type: mysql
  sql:
    dsn: leapsuser:leapspass@tcp(localhost:3306)/leaps
    db_table:
      table: leaps_documents
      id_column: ID
      content_column: CONTENT
```

### PostgreSQL Example

Using default db_table values

```YAML
storage:
  type: postgres
  sql:
    dsn: postgres://leapsuser:leapspass@localhost:5432/leaps?sslmode=disable
```

## Serving Static Files

Leaps will assume that your static web files are being served elsewhere (this is recommended), however, leaps is capable of serving basic web pages itself. If your intention is to have a quick and simple deployment this can be a good option.

To have leaps serve your files you simply choose an endpoint to serve the static files from and the directory to search within, here's an example:

```YAML
http_server:
  static_path: /
  socket_path: /socket
  address: :8080
  www_dir: ../static/example
```

In this example we serve all of our static files at '/', and look for these files within '../static/example' (relative to the path of the binary), whilst still serving our websocket connections at '/socket'.

## Authentication

Leaps has the capability to enforce authentication of document joining and creation through one time use session keys. To use this you simply configure how these session keys should be accessed by leaps, create those keys with your auth service once a user is validated, and in the client code you submit the session key along with your document join request.

There is currently only one configurable solution for sharing session keys with leaps, but new options can be easily and quickly added so please make a request if this interests you.

### Redis Authentication

Leaps can be configured to use Redis for authentication. A service can provide an access token to leaps on behalf of a prospective user by adding a single key to the shared redis instance that outlines the type of access to be provided.

The key should be the unique, one-use access token that is also shared with the user. The value is a JSON blob that details the credentials and access level of the authentication:

Key:   `<token>`
Value: `{ "access_level":"<access_level>", "user_id":"<user_id>", "document_id":"<document_id>" }`

<token>        The shared token that the user is also given and subsequently provides to leaps.
<access_level> The access level that your service wishes to grant the user.
<user_id>      The id of the authenticated user.
<document_id>  The id of the document, omit or leave this blank if you are granting CREATE access.

The options for <access_level> are `CREATE`, `EDIT` and `READ`.

Once leaps has read and verified the auth token it will delete the key. Key/value pairs should have a TTL such that they will expire if not used.

Your configuration for leaps should direct towards the Redis service, here's an example config:

```YAML
authenticator:
  type: redis
  allow_creation: false
  redis_config:
    url: 127.0.0.1:6379
```

Here we have specified that we wish to use the "redis" type of authenticator, and that the document creation should never be permitted since this is managed by another service. The redis_config section simply requires a URL to the service.

On the client side we need to obtain the auth key and then provide it as part of our join_document call:

```JavaScript
leaps_client.join_document(user_id, auth_key, document_id);
```

And leaps will handle the rest.

## Logging

Leaps will print log events above a certain threshold to stdout. Leaps supports seven log levels:
- **FATAL**
- **ERROR**
- **WARN**
- **INFO**
- **DEBUG**
- **TRACE**
- **ALL**

To set the level the config option is:

```YAML
logger:
  level: INFO
```

Here we set it to INFO, which is also the default value.

## Metrics Page

Sometimes log events aren't enough to easily observe the performance and behaviour of your service, some internal events and measurements within leaps are tracked as metrics. Leaps can be configured to forward metrics to services of your choice (riemann, for example). Alternatively, you can access metrics as a JSON blob at any time through the admin HTTP service within leaps. The endpoint for the request will be the path of your admin server with `/stats` appended.

Since the unformatted JSON itself isn't particularly readable there is a webpage written for you that presents and continuously polls for updated stats. These static web files can be found in ./static/stats, and to get leaps to host these files there is another config entry for the static file endpoint and its target directory. Here's an example:

```YAML
admin_server:
  static_path: /
  path: /
  address: localhost:4040
  www_dir: ../static/stats
```

This config prompts leaps to spawn an admin HTTP service bound to `localhost:4040`, where both the static file and API endpoints are prefixed with `/` (root), and static files are served from the folder ../static/stats. With this configuration you can view the stats page at http://localhost:4040.
