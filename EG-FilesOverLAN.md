Share Files Over LAN
====================

Leaps has built in capabilities to share your local file system, this can be used to easily and quickly set up pair programming environments over LAN. Here is an example of sharing a source directory tree.

##Step one, download and extract

```bash
wget https://github.com/Jeffail/leaps/releases/download/v0.1.3/leaps-linux_amd64.tar.gz -O leaps.tar.gz
tar -xvf ./leaps.tar.gz
cd leaps
```

Here we have downloaded the linux 64-bit binary, change the url to suit your architecture of choice (find them at [github releases](https://github.com/Jeffail/leaps/releases)).

We are going to install leaps, this copies the binary into `/usr/sbin/leaps` and some config and static web files into `/etc/leaps`.

**NOTE**: Leaps can be installed with the `--daemon` option which launches it at boot up, we do **not** want this, so if you have previously installed leaps then uninstall it before proceeding.

```bash
sudo ./install.sh
```

##Step two, configure leaps

After installing we ended up with a default config file in `/etc/leaps/config.yaml`, we need to replace this with a configuration for local file system access. Leaps comes with a premade file for our purposes in `./config/leaps_share.yaml`, so lets copy it:

```bash
cp ./config/leaps_share.yaml /etc/leaps/config.yaml
```

Read the new config and you should see:

```yaml
logger:
  prefix: '[leaps]'
stats:
  prefix: leaps
  retain_internal: true
curator:
  storage:
    type: file
    store_directory: .
  authenticator:
    type: file
    file_config:
      share_path: .
      path: /files
http_server:
  static_path: /
  socket_path: /socket
  address: :8001
  www_dir: /etc/leaps/www/share_dir
```

The values `curator.storage.store_directory` and `authenticator.file_config.share_path` should both point to our desired share path. Right now it's set to share whichever directory leaps is run in. You can change these values into any directory or file path, relative or absolute.

The HTTP address to bind to is set with `http_server.address`. Currently we bind to port 8001, you might want to change this.

Finally, the value `http_server.www_dir` points to a path containing our web client static files. Leaps comes packed with a fully functional interface for editing local files in the ACE web editor, it uses a CDN to obtain the ACE js files. If you wish to download a local copy of these files you can do the following:

```bash
( cd /etc/leaps/www/share_dir && ./dl_ace.sh )
```

##Step three, choose a directory to share

That's it, you should now be ready to run leaps for sharing files. Navigate to your source code and run leaps:

```
$ cd ~/src/code/cool_project_to_share
$ leaps
Config file not specified, reading from /etc/leaps/config.yaml
Launching a leaps instance, use CTRL+C to close.

2015-01-20T23:02:31Z [leaps] <INFO> Serving file search API at path: /files
2015-01-20T23:02:31Z [leaps][http] <INFO> Listening for websockets at address: :8001/socket
2015-01-20T23:02:31Z [leaps][http] <INFO> Serving static file requests at address: :8001/
2015-01-20T23:02:31Z [leaps][stats] <INFO> Listening for stats requests at address: localhost:4040/stats
```

You should see an output something like this, you don't need to specify the configuration file location since leaps checks for the path `/etc/leaps/config.yaml`.

Now open a browser at the address `http://localhost:8001`, or whatever you changed the bind address to, and you should see the editing window. You can invite others to edit these files by finding out your LAN IP and giving them the URL `http://<yourIPhere>:8001`.
