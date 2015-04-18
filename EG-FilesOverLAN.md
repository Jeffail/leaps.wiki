Share Files Over LAN
====================

Leaps has built in capabilities to share your local file system, this can be used to easily and quickly set up pair programming environments over LAN. Here is an example of sharing a source directory tree.

## Step one, download and extract somewhere memorable

In this example we're placing leaps into `/opt/leaps`.

```bash
wget https://github.com/Jeffail/leaps/releases/download/v0.4.0/leaps-linux_amd64.tar.gz
tar -xvf ./leaps-linux_amd64.tar.gz
sudo mv ./leaps /opt/
cd /opt/leaps
```

Here we have downloaded the linux 64-bit binary, change the url to suit your architecture of choice (find them at [github releases](https://github.com/Jeffail/leaps/releases)).

And optionally add the directory `/opt/leaps/bin` to your PATH environment variable (otherwise you will need to run leaps with `/opt/leaps/bin/leaps`).

`PATH=/opt/leaps/bin:$PATH`

Also add the above to ~/.profile to make sure it's set automatically.

## Step two, configure leaps

If we run leaps from `/opt/leaps/bin/leaps` (or wherever you placed it) then it will automatically select a `config.yaml` file in the parent directory (`/opt/leaps/config.yaml`). Let's copy this file from one of the examples:

```bash
cp ./config/leaps_share.yaml ./config.yaml
```

For more information about the values in this config file read the [Configuration page](https://github.com/Jeffail/leaps/wiki/Configuration). The jist of this config is that whenever we run the command `leaps` we begin sharing the files in our current working directory at `http://localhost:8001`.

## Step three, choose a directory to share

That's it, you should now be ready to run leaps for sharing files. Navigate to your source code and run leaps:

```
$ cd ~/src/code/cool_project_to_share
$ leaps
Config file not specified, reading from /opt/leaps/config.yaml
Launching a leaps instance, use CTRL+C to close.

2015-01-20T23:02:31Z [leaps] <INFO> Serving file search API at path: /files
2015-01-20T23:02:31Z [leaps][http] <INFO> Listening for websockets at address: :8001/socket
2015-01-20T23:02:31Z [leaps][http] <INFO> Serving static file requests at address: :8001/
2015-01-20T23:02:31Z [leaps][stats] <INFO> Listening for stats requests at address: localhost:4040/stats
```

You should see an output something like this. Now open a browser at the address `http://localhost:8001`, or whatever you changed the bind address to, and you should see the editing window. You can invite others to edit these files by finding out your LAN IP and giving them the URL `http://<yourIPhere>:8001`.
