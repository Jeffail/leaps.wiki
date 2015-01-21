Leaps with postgreSQL
=====================

Leaps works with many document storage solutions, postgreSQL is more suited for large scale web applications. Here is a quick example of connecting the two together.

##Step one, download and extract

```bash
wget https://github.com/Jeffail/leaps/releases/download/v0.1.2/leaps-linux_amd64-v0.1.2.tar.gz -O leaps.tar.gz
tar -xvf ./leaps.tar.gz
cd leaps
```

Here we have downloaded the linux 64-bit binary, change the url to suit your architecture of choice (find them at [github releases](https://github.com/Jeffail/leaps/releases)).

First lets get postgreSQL installed (on debian) and set up a user and document table. Leaps also lets you use other databases and the list will grow over time, check out [here](https://github.com/Jeffail/leaps/wiki/Configuration#curatorstorage).

```bash
sudo apt-get install postgresql

# Create leaps user
sudo useradd -s /bin/bash leaps
sudo su -c 'echo leaps:leaps | chpasswd'

# Create leaps psql user and database
sudo -u postgres psql -c "CREATE USER leaps PASSWORD 'leaps'"
sudo -u postgres psql -c "CREATE DATABASE leaps OWNER leaps;"

# Using our new leaps psql user and database we create our table (with ID and content fields only for simplicity)
sudo -u leaps psql -d leaps -c "CREATE TABLE documents (ID varchar(200) PRIMARY KEY, CONTENT text NOT NULL);"

# Insert an example file
sudo -u leaps psql -d leaps -c "INSERT INTO documents (ID, CONTENT) VALUES ('example_doc', 'Hello world');"
```

##Step two, configuration

Using leaps is all about configuration, when you run leaps you can specify a config file with `-c example.yaml`, otherwise the default values are used.

Whether you have loaded a config file or not you can get a full summary of the loaded config values with `--print-yaml` or `--print-json`, this is useful for generating a fresh config or validating that your configuration was correct.

Let's make a simple configuration for accessing a postgreSQL table. We haven't got a web server installed, but leaps is able to serve static files itself, so we shall also configure a static file location.

```yaml
curator:
  storage:
    type: postgres
    sql:
      dsn: postgres://leaps:leaps@localhost:5432/leaps?sslmode=disable
      db_table:
        table: documents
        id_column: ID
        content_column: CONTENT
http_server:
  static_path: /
  socket_path: /socket
  address: :8080
  www_dir: ./www
```

This config file leaves out most options as the defaults are sufficient, you can get the full list of values with `--print-yaml`.

To set up postgreSQL we specify that we want to use 'postgres' as our storage type, a [data source name](https://en.wikipedia.org/wiki/Data_source_name) for our database and the table and column names for ID and content fields.

To set up the static file hosting we simply specify the url paths for static files as well as websocket connections, an address to bind to and the folder to search for static files within. Let's also quickly make the www dir in our current directory.

```bash
mkdir ./www
```

Save the above configuration as config.yaml and we can now move on.

##Step three, run leaps

To use our new config file we can run leaps as follows...

```bash
./leaps -c ./config.yaml
```

This should output:

```text
Launching a leaps instance, use CTRL+C to close.

2015-01-03T02:13:14Z [service][http] <INFO> Listening for websockets at address: :8080/socket
2015-01-03T02:13:14Z [service][http] <INFO> Serving static file requests at address: :8080/
2015-01-03T02:13:14Z [service][stats] <INFO> Listening for stats requests at address: localhost:4040/stats
```

Otherwise if you see something like `Curator error: failed to prepare create statement: dial tcp 127.0.0.1:5432: connection refused` then your DSN is wrong or postgreSQL isn't running.

##Step four, write the client

The leaps client library can be found in ./js, the only script you need is leaps-all.js or leaps-all-min.js, which has support for all editors. However, since we're only using a textarea we can use the smaller leaps-textarea.js script. Copy this script into your ./www directory.

```bash
cp ./js/leaps-textarea.js ./www
```

Writing a client in leaps is very easy for simple use cases, and scales in complexity as your requirements build up. Assuming that we don't care about about account authorization and we're happy with a simple textarea interface we can make do with the following page:

```html
<html>
	<head>
		<script type="text/javascript" src="/leaps-textarea.js"></script>
		<script type="text/javascript">
			window.onload = function() {
				var client = new leap_client();
				client.bind_textarea(document.getElementById("test"));

				client.on("connect", function() {
					client.join_document("example_doc");
				});

				client.connect("ws://" + window.location.host + "/socket");
			};
		</script>
	</head>
	<body>
		<h1>Leaps Example</h1>
		<textarea style="width:80%; min-width:300px" id="test" rows="30">Not connected.</textarea>
	</body>
</html>
```

Save this page as `./www/index.html` and open it in a browser at `http://localhost:8080`.

The page is pretty ugly, but it should bind a fresh leaps client to the textarea and connect to the document "example_doc", which we created when we first installed and set up postgreSQL. If you see `Not connected` in the textarea then make sure leaps is still running.

If it worked then you should be able to open the page in multiple browser tabs and see edits sync across all of them, and that's it!

##Step five, run as a daemon

Leaps comes with an init.d script that runs leaps when the server boots up. You can install the script with `sudo ./install.sh --daemon`, this also copies the leaps binary into `/usr/sbin/leaps`, and copies a default config file into `/etc/leaps/config.yaml`.

Since we already have our own configuration lets overwrite the installed config with

```bash
sudo cp ./config.yaml /etc/leaps/config.yaml
```

and also copy our web client over

```bash
sudo mv ./www /etc/leaps/www/psql_client
```

With these files moved we now need to edit our configuration

```bash
sudo vim /etc/leaps/config.yaml
```

and change the following last line

```yaml
	www_dir: ./www
```

to point to the new client directory

```yaml
	www_dir: /etc/leaps/www/psql_client
```

That's it, make sure you are no longer running leaps and then do `sudo service leaps start`, logging should appear in `/var/log/leaps.log`.
