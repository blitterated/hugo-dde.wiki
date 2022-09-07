

```sh
cat <<"EOF" > type
longrun
EOF
```

### Create a `run` script to start the Hugo server.

By default, s6-overlay's current version defaults the `PATH` environment variable to `/command:/usr/bin:/bin`. We'll put `hugo` in `/usr/bin`, so we should be ok.

```sh
cat <<"EOF" > run
#!with-contenv execlineb
hugo server -D --bind "0.0.0.0" -s "/blog"
EOF
```

__NOTE:__ The `-s` switch passed to `hugo server` is important. It let's Hugo know where the site's root is. Otherwise, when s6 starts the server, it bails out with the following error.

```text
Error: Unable to locate config file or config directory. Perhaps you need to create a new site.
       Run `hugo help new` for details.
```

Whatever path you supply to the `-s` switch will also have to be provided to `docker run`'s `-v` switch for the bind mount. That's because the website's source code, including `config.toml`,  will be on the host's filesystem.
Mark it executable.

```sh
chmod +x run
```

### Create a `finish` script to send SIGINT to the Hugo server process.

```sh
cat <<"EOF" > finish
#!with-contenv execlineb
kill -INT $(ps -ef | grep "hugo server" | grep -v "grep" | awk '{ print $2 }')
EOF
```

Mark it executable.

```sh
chmod +x finish
```

### Create an empty file who's name will let s6 know about Hugo's service definition.

```sh
touch hugo
```

### Create and build the image

The Dockerfile builds on the [Docker Dev Environment](https://github.com/blitterated/docker_dev_env) image. Make sure that one is already built and available on your host with the image name `dde`.

It also does the following:

* installs a specific version of Hugo from one of their tarball releases
* copies `type`, `run`, and `finish` into `/etc/s6-overlay/s6-rc.d/hugo/`
* copies `hugo` into `/etc/s6-overlay/s6-rc.d/user/contents.d/` to let s6 know our hugo service exists

Installing from a release tarball gets us much more recent releases than we can with `apt`.

* [Install Hugo from a Tarball](https://gohugo.io/getting-started/installing/#install-hugo-from-tarball)
* [Hugo releases](https://github.com/gohugoio/hugo/releases)

```sh
FROM dde

ARG HUGO_VERSION=0.102.3

RUN (cd /tmp && curl -LO "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_Linux-64bit.tar.gz") && \
    tar -C /usr/bin -zxvf "/tmp/hugo_extended_${HUGO_VERSION}_Linux-64bit.tar.gz" && \
    rm -rf /tmp/*

COPY type /etc/s6-overlay/s6-rc.d/hugo/type
COPY run /etc/s6-overlay/s6-rc.d/hugo/run
COPY finish /etc/s6-overlay/s6-rc.d/hugo/finish
COPY hugo /etc/s6-overlay/s6-rc.d/user/contents.d/hugo

CMD ["/usr/bin/env", "bash"]
```

Build the image.

```sh
docker build -t s6hugo .
```

Run the image

```sh
docker run -it --rm \
           -v "$(pwd)":/blog \
           -w /blog  --name hugo-docker-s6 \
           -p 1313:1313 \
           s6hugo
```

### Troubleshooting

Before we run a container, let's take a look at how we can troubleshoot any issues with the hugo server service.

`s6-rc` and `s6-rc-db` are used to interact with services and the service database

#### Stopping/restarting the hugo server while leaving the container up

stop:

```sh
s6-rc -d change hugo
```

start:

```sh
s6-rc -u change hugo
```

#### List active (I think) services monitored by s6-rc:

```sh
s6-rc-db -c /run/s6/db list all

s6-rc -d list

s6-rc -a list
```

#### Manually running service scripts

s6-overlay will compile services found in  `/etc/s6-overlay/s6-rc.d/` into a database found at `/run/s6/db/servicedirs/` while starting up.

You really shouldn't ever do this, but sometimes it's handy for troubleshooting.

Run the service once manually:

```sh
/run/s6/db/servicedirs/hugo/run
```
