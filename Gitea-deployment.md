One of our lighthouse goal was to deploy a "complex" Go application.

We have choosen [Gitea](https://github.com/go-gitea/gitea), since it has the backend written in Go and a Javascript frontend. It also needs a MySQL database.

The first attempt was just trying to deploying it without any further intervention. The build seemed to be fine, but it was missing the frontend completely.

Checking about this in the Paketo Slack channel it seems that the Go buildpack is not supporting javascript frontends.

https://paketobuildpacks.slack.com/archives/CULAS8ACD/p1679324126653309?thread_ts=1679323638.153079&cid=CULAS8ACD

They were advising to use a set of buildpacks to build the frontend and the backend.

To locally build the application is enough running a `make` command, so we tried to implement a custom builder with the needed dependency and just a "Make" buildpack.

During our tests we have seen that the Gitea application needs also the `git` package at runtime, so we had to fork the [https://github.com/paketo-buildpacks/bionic-full-stack](Paketo Full Stack) and add this package to the Run image.

## Stack

After adding the `git` package to the `packages` section in the [https://github.com/paketo-buildpacks/bionic-full-stack/blob/bc381e9905589c2bfad33cee95d05c0f46ae1e57/stack/stack.toml#LL214C3-L214C3]([run.args]) we can build the stack with

```
./scripts/create.sh
```

This will build two OCI images, that we can extract, copy and push

```
mkdir build/build && tar -xf build/build.oci -C build/build
skopeo -v copy oci:build/build docker-daemon:ghcr.io/enrichman/bionic-full-stack-build:latest
docker push ghcr.io/enrichman/bionic-full-stack-build:latest

mkdir build/run && tar -xf build/run.oci -C build/run
skopeo -v copy oci:build/run docker-daemon:ghcr.io/enrichman/bionic-full-stack-run:latest
docker push ghcr.io/enrichman/bionic-full-stack-run:latest
```



## Buildpack

A buildpack is made of a `buildpack.toml` with some metadata, and a couple of scripts that will tell if the buildpack needs to be run (the `detect` phase) and what to do during the `build` phase.

### buildpack.toml

This `buildpack.toml` contains some info about the buildpack itself, and with which stack can run. So our buildpack can run with any stack with the `build-essential` package in the build image.

```toml
api = "0.7"

[buildpack]
id = "make"
version = "0.0.1"
name = "Make Buildpack"

[[stacks]]
id = "*"
mixins = ["build:build-essential"]
```

### detect

The `detect` script will check if the buildpack will partecipate to the build. If there is no `Makefile` we fail, because that's the only thing that we need.

We also append to the build plan the requirements of this specific buildpack (Node and Go).

```bash
#!/usr/bin/env bash
set -eo pipefail

# 1. CHECK IF APPLICABLE
if [[ ! -f Makefile ]]; then
    echo Makefile not found
    exit 100
fi

# 1. GET ARGS
plan_path=$2

# 2. DECLARE DEPENDENCIES
cat >> "${plan_path}" <<EOL
# Buildpack requires this dependency
#
# NOTE: Everything aside from 'name' is simply additional information that the providing buildpack can use to resolve
#       the dependency.
#
[[requires]]
name = "node"
# version = "*"

[requires.metadata]
build = true

[[requires]]
name = "go"

[requires.metadata]
build = true
EOL
```

### build

The `build` script will execute the actual build. This will run the `TAGS="bindata" make build` command, and will add to the `launch.toml` file the process that will be executed.

```bash
#!/usr/bin/env bash
set -eo pipefail

echo "---> Make buildpack"

# INPUT ARGUMENTS
platform_dir=$2
env_dir=${platform_dir}/env
layers_dir=$1
plan_path=$3


TAGS="bindata" make build

cat >> "${layers_dir}/launch.toml" <<EOL
[[processes]]
type = "web"
command = "./gitea"
default = true
EOL

echo "---> Done"
```

## Builder

A builder contains the definition on how the buildpack are going to be executed, and on which stack. Note that we had to fork and use the same stack ID of the Paketo Full Stack because some of the buildpacks that we want to reuse will work only with this stack ([https://github.com/paketo-buildpacks/node-engine/blob/main/buildpack.toml#L29](link)).

The `builder.toml` contains the buildpacks references and their execution order/groups.

We are using the `node-engine` buildpack that will provide the needed Node dependency, the `go-dist` buildpack that will provide the needed Go dependency, and the custom local `make` buildpack that will run the build executing the `make` command, defining the right launch process

```toml
[[buildpacks]]
id = "make"
version = "0.0.1"
uri = "../../buildpacks/make"

[[buildpacks]]
uri = "docker://gcr.io/paketo-buildpacks/node-engine:1.3.0"
version = "1.3.0"

[[buildpacks]]
uri = "docker://gcr.io/paketo-buildpacks/go-dist:2.3.0"
version = "2.3.0"

[[order]]

  [[order.group]]
    id = "paketo-buildpacks/node-engine"
    version = "1.3.0"

  [[order.group]]
    id = "paketo-buildpacks/go-dist"
    version = "2.3.0"

  [[order.group]]
    id = "make"
    version = "0.0.1"

[stack]
id = "io.buildpacks.stacks.bionic"
build-image = "ghcr.io/enrichman/bionic-full-stack-build:latest"
run-image = "ghcr.io/enrichman/bionic-full-stack-run:latest"
```

To package the builder we can use `pack`

```
pack builder create ghcr.io/enrichman/gitea-builder:0.0.1 --config ./test/builders/maker/builder.toml
```

```
docker push ghcr.io/enrichman/gitea-builder:0.0.1
```

## Deploy Gitea

Once that we have everything in place we can push our code **as is**!
The Gitea app will listen by default on the 3000 port, but instead of defining a different port since the version `1.8.0` we can explicit a different port with the `appListeningPort` chart value

```
epinio app push -p . --name gitea \
    --builder-image ghcr.io/enrichman/gitea-builder:0.0.2 \
    --chart-value appListeningPort=3000
```

The app will be available, and now we just need to provide the proper database to it.


## Issues

During the tests we have faced several issues due to local/remote images, caching, or permissions. To avoid these is better to provide always the full reference of a public repository.
