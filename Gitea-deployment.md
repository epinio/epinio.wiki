One of our lighthouse goal was to deploy a "complex" Go application.

We have choosen [Gitea](https://github.com/go-gitea/gitea), since it has the backend written in Go and a Javascript frontend. It also needs a MySQL database.

The first attempt was just trying to deploying it without any further intervention. The build seemed to be fine, but it was missing the frontend completely.

Checking about this in the Paketo Slack channel it seems that the Go buildpack is not supporting javascript frontends.

https://paketobuildpacks.slack.com/archives/CULAS8ACD/p1679324126653309?thread_ts=1679323638.153079&cid=CULAS8ACD

They were advising to use a set of buildpacks to build the frontend and the backend.

To locally build the application is enough running a `make` command, so we tried to implement a custom builder with the needed dependency and just a **Make** buildpack.

## Make buildpack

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

The `builder.toml` is this one:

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
build-image = "enrichman/bionic-full-stack-build:latest"
run-image = "enrichman/bionic-full-stack-run:latest"
run-image-mirrors = ["ghcr.io/enrichman/bionic-full-stack-run:latest"]
```

We are using the same stack of the Paketo Full Builder.

We are using just three buildpacks:
- the `node-engine` buildpack will provide the needed Node dependency
- the `go-dist` buildpack will provide the needed Go dependency
- the custom local `make` buildpack will just run a `make` command, and define the right launch process

Custom stack

```
./scripts/create.sh

mkdir build/build && tar -xf build/build.oci -C build/build
skopeo -v copy oci:build/build docker-daemon:enrichman/bionic-full-stack-build:latest

mkdir build/run && tar -xf build/run.oci -C build/run
skopeo -v copy oci:build/run docker-daemon:enrichman/bionic-full-stack-run:latest
```


```
docker tag enrichman/bionic-full-stack-run:latest ghcr.io/enrichman/bionic-full-stack-run:latest
docker tag enrichman/bionic-full-stack-build:latest ghcr.io/enrichman/bionic-full-stack-build:latest

docker push ghcr.io/enrichman/bionic-full-stack-run:latest
docker push ghcr.io/enrichman/bionic-full-stack-build:latest
```

```
pack builder create gitea-builder:maker --config ./test/builders/maker/builder.toml
```

```
docker tag gitea-builder:maker ghcr.io/enrichman/gitea-builder:maker
docker push ghcr.io/enrichman/gitea-builder:maker
```


-------
```
k3d image import -c epinio-acceptance gitea-builder:maker
```

```
epinio app push -p . --name gitea --builder-image gitea-builder:maker
ERROR: failed to export: get run image top layer SHA: image "registry.epinio.svc.cluster.local:5000/apps/workspace-gitea:1f403efde934f8b1" has no layers
```

```
docker tag enrichman/bionic-full-stack-run:latest ghcr.io/enrichman/bionic-full-stack-run:latest
docker push ghcr.io/enrichman/bionic-full-stack-run:latest
```


-----
cache issues

```
pack builder create ghcr.io/enrichman/gitea-builder:0.0.1 --config ./test/builders/maker/builder.toml
docker push ghcr.io/enrichman/gitea-builder:0.0.1
```