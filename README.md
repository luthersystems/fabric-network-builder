# Fabric network builder

fabric-network-builder generates a local Hyperledger Fabric network, brings
it up, and installs chaincode on it. It is one Go binary in the
`luthersystems/fabric-network-builder` image. It supports Fabric 2.5 and
later.

The binary does all the Fabric work itself:

| Step | How |
|---|---|
| Crypto material | Fabric's cryptogen code, in process |
| Channel genesis block | Fabric's configtxgen code, in process |
| Start and stop the network | The Docker Compose library, through the Docker API |
| Orderer joins the channel | The orderer's channel participation API (port 7053) |
| Peers join, chaincode install, approve and commit | The peers' gRPC admin and gateway APIs ([fabric-admin-sdk](https://github.com/hyperledger/fabric-admin-sdk)) |

So the image has no Fabric, docker or compose binary, and a project needs no
copy of the peer scripts. `third_party/fabric/README.md` tells why the
builder keeps a copy of some Fabric code.

## Run it

Mount the project directory at the same path in the container, and mount
the Docker socket (for `up`, `install`, `invoke` and `down`).

The image runs as `nobody`. It has the binary on Alpine, with no bash, zip or
git. Run it as your own user, so the files it writes belong to you, and add
the Docker socket's group, so it can use the socket. Ask a container for that
group: on Docker Desktop it is not the group of the host's socket file.

```sh
PROJECT_PATH=$(pwd)
IMAGE=luthersystems/fabric-network-builder
SOCK=/var/run/docker.sock
SOCK_GID=$(docker run --rm --entrypoint stat -v "$SOCK:$SOCK" "$IMAGE" -c %g "$SOCK")
docker run --rm -it \
    -u "$(id -u):$(id -g)" --group-add "$SOCK_GID" \
    -v "$SOCK:$SOCK" \
    -v "$PROJECT_PATH:$PROJECT_PATH" \
    -w "$PROJECT_PATH" \
    "$IMAGE" \
    COMMAND [OPTIONS]
```

`--chown USER:GROUP` stays for callers that run the image as root (the
substrate and ui-core Makefiles use `-u root --chown ...`); it changes the
owner of the files the builder writes.

`fabric-network-builder.sh` wraps this command. Link it into your PATH:

```bash
ln -s "$(pwd)/fabric-network-builder.sh" /usr/local/bin/fabric-network-builder
```

The builder reaches the nodes at their container addresses on the network.
When it runs in a container, it connects that container to the network for
the command and disconnects it after. Run it from the image. A binary on a
macOS host cannot reach the container addresses.

`fabric-network-builder --help` and `fabric-network-builder COMMAND --help`
list every option.

## Commands

| Command | What it does |
|---|---|
| `generate` | Writes the compose files, `configtx.yaml` and `crypto-config.yaml`, then the crypto material and the channel genesis block. `--template` writes only the files; `--no-template` makes only the material from the files you have. `--archive FILE` writes a `.tar.xz` and leaves the directory alone. |
| `extend` | Adds the crypto material for new orgs or peers in `crypto-config.yaml` and keeps the rest. |
| `up` | Starts the network and makes the channel. A network from this version: each orderer joins with `channel-artifacts/<channel>.block`, then each peer joins. A network from v0.0.10 or earlier (orderers on the system channel): the builder sends the signed `channel.tx`, the peers join, and each org sends its `<MSP>anchors.tx`. A channel or a member that exists is kept, so `up` is safe to run again. |
| `install NAME VERSION "VARIANTS" /chaincodes/PKG.tar.gz` | Installs each variant's package on every peer, approves it for every org and commits it on the channel, at the next sequence. |
| `invoke [--init] [--peer peerJ.orgI]... NAME '{"Args":[...]}'` | Submits a chaincode transaction, endorsed by the first peer of each org (or the `--peer` list), and waits until it is committed. `--init` calls the chaincode's Init, for `install --init-required`. Prints the response. |
| `generatecc NAME VERSION "VARIANTS" /chaincodes/PKG.tar.gz` | Builds the chaincode packages and their package IDs (`chaincodes/<variant>-<version>.id`). |
| `ansible-vars [-o FILE] [--generate-from ENV]` | Writes `k8s_fabric_channel_artifacts`, `k8s_fabric_collections` and `k8s_fabric_crypto_config` (base64 zips of `channel-artifacts/` and `crypto-config/`, base64 `collections.json`) for the mars Kubernetes roles. The file holds private keys and is mode 0600. `--generate-from ENV` first generates the network sized by the Ansible env file (`num_orgs`, `num_peers`, `num_orderers`, `k8s_fabric_network_domain_root`), unless `crypto-config/` exists and `--force` is not given. This replaces the mars sandbox template's `fabric/fnb-gen.sh`. |
| `down` | Stops the network, removes its volumes and the chaincode containers and images. |
| `cert_expiries` | Prints the expiry of each certificate. |
| `reissue` | Renews leaf certificates in place (see below). |

### Example

```sh
fabric-network-builder generate --domain-name luther.systems
fabric-network-builder up
fabric-network-builder install mycc v1.0 mycc /chaincodes/mycc-v1.0.tar.gz
fabric-network-builder down
```

The network that `up` starts has no orderer system channel. `generate`
writes the channel's genesis block, `channel-artifacts/<channel>.block`, with
the anchor peers in it. Only the `etcdraft` orderer type is generated.

`generate` also writes the files that the mars Kubernetes roles use to start
a Fabric 2.5 network the v0.0.10 way: `channel-artifacts/genesis.block` (the
system channel), `channel.tx` and `<MSP>anchors.tx`.

`generate` also writes `fabric-network.json`, the network's topology (domain,
org, peer and orderer indices, endorsement policy). `up`, `install` and the
other commands read it, because `generate`'s options are not passed again.
Keep it with the other generated files.

Since [#35](https://github.com/luthersystems/fabric-network-builder/issues/35),
`generate` writes no v0.0.10 `scripts/*.sh` and no `cli` service in
`docker-compose-cli.yaml`; use the builder's commands (`up`, `install`,
`invoke`, `ansible-vars`) instead. `up` still runs a network that an older
builder generated: it reads the topology from that network's
`scripts/variables.sh` and starts the `cli` service its compose file has.

### Private data collections

A network has two private data collections, with every org as a member of each:

| Collection | What it holds |
|---|---|
| `private` | The phylum's private data. |
| `connectorhub` | The connector requests of substrate. A phylum that sends connector requests, flows included, needs it from the substrate release with luthersystems/substrate#1298 on. |

They are separate because the reply to a request purges the request. A purge
next to a plain delete in one collection makes a peer that was down lose data of
that collection for good (luthersystems/substrate#1288).

An `nchoose2` network has only its org-pair collections. It has no `private`
collection, so it could not send connector requests before either. Add both
collections to its `collections.json` if you need them.

**A network that you generated before.** `generate` does not run again on it. Add
`connectorhub` to its `collections.json`: copy the entry of `private` and change
the name. The next `install` commits the new definition. Do this before you
install a substrate that needs it.

### Fabric release

To run the network on another Fabric release than the default of the image,
set `FNB_IMAGETAG` in the container's environment:

```sh
docker run -e FNB_IMAGETAG=3.1.4 ... luthersystems/fabric-network-builder up
```

It sets the peer, orderer and ccenv image tag. A tag before 2.5 is refused.
A network that an older builder generated has a `cli` service that runs
`fabric-tools`, which Fabric 3 does not publish, so for a 3.x tag it stays on
the image's own 2.5 tag. `FNB_TOOLSIMAGETAG` sets its tag.

`tests/network-smoke.sh IMAGE TAG` generates a network, brings it up on that
tag, checks that every node joined the channel and commits a chaincode
definition. CI runs it on 2.5 and 3.1.

### Image registry

The images come from Docker Hub's `hyperledger` namespace by default. To
pull them from a mirror, such as an ECR pull-through cache of Docker Hub,
set `FNB_IMAGENS` to the registry and path in front of each image name:

```sh
docker run -e FNB_IMAGENS=123456789012.dkr.ecr.us-east-1.amazonaws.com/docker-hub/hyperledger \
  ... luthersystems/fabric-network-builder up
```

The orderer, peer and CouchDB services (and the `cli` service of an older network) use it, and so
do the images the peers pull themselves: `fabric-ccenv` to build a Go
chaincode and `fabric-baseos` to run it. The peers' Docker daemon must be
able to pull from the mirror too. The value is lowercase path parts with an
optional registry host (and port) first, with no tag and no trailing `/`.
The builder refuses another value before it starts a container.

Fabric CA and CouchDB release apart from Fabric, so `FNB_IMAGETAG` does not
move their tags. `FNB_BASEIMAGETAG` sets the `fabric-couchdb` tag, for a
mirror that holds other tags than the image's defaults. `FNB_CAIMAGETAG`
sets `CA_IMAGE_TAG`, the `fabric-ca` tag in `docker-compose-e2e.yaml`. The
builder writes that file but does not start its CA services, and it keeps
`$IMAGE_NS` and `$CA_IMAGE_TAG` in it for the tool that runs it.

With none of these set, the network runs the same images as before.
`tests/network-smoke.sh` checks that every node runs an image from
`FNB_SMOKE_IMAGENS` when it is set; CI runs a 3.1 leg with
`docker.io/hyperledger`.

### Published ports

The orderer, peer, CA and chaincode services publish their ports on
`127.0.0.1` only (IPv4: use `127.0.0.1`, not a `localhost` that resolves to
`::1`). The network uses test credentials and has no real
authentication, so by default other machines on your network cannot reach
it. Containers on the `byfn` network reach the nodes by name, not through
these ports. The builder sets the address when it loads the compose files,
so a compose file that an older builder wrote binds to it too. A port that
the file gives an address keeps it.

Set `FNB_PUBLISH_ADDR` to publish on another address, for example
`FNB_PUBLISH_ADDR=0.0.0.0` for every interface, as v0.1.1 and earlier did.
The first `up` of a running network with this release recreates its
containers once, because their ports change.

## The same network on Kubernetes (k3d)

`up` runs the network in Docker Compose, which is quick but not how a
deployed network runs. `make k3d-up` runs it on a local k3d (k3s in Docker)
cluster instead, deployed by the same mars roles, Helm charts and Fabric
scripts as our EKS networks, so you can debug them locally. This builder
makes the cluster and the crypto material; mars's plays do the deploy. See
[k3d/README.md](k3d/README.md). luthersystems/sandbox's `make up` runs the
sandbox services on it.

## Chaincode as a Service (CCaaS)

`generatecc --ccaas` packages each chaincode variant as a CCaaS stub and emits
`docker-compose-ccaas.yaml` with one service per variant. Every service runs
the `luthersystems/substrate:$CHAINCODE_VERSION` image by default (substrate
phyla use this path).

To run a non-substrate CCaaS container alongside substrate phyla, pass
`--image-override NAME=IMAGE` (repeatable). `NAME` must match a variant listed
in `cc_variants`; an unknown name exits with a non-zero status.

```bash
fabric-network-builder generatecc --ccaas \
    --image-override external=luthersystems/externalcc:$CHAINCODE_VERSION \
    mycc v1.0 "a b external" /chaincodes/mycc-v1.0.tar.gz
```

With that invocation the generated compose file assigns
`luthersystems/externalcc:$CHAINCODE_VERSION` to `external-peer0` and leaves
`a-peer0`/`b-peer0` on the substrate default.

Each service gets its package ID (`chaincodes/<name>-<version>.id`) as its
command, written into the compose file, so you need no `.env` file. A compose
file from v0.0.x has `$CCID_<NAME>` instead; for it the builder sets
`CCID_<NAME>` from the `.id` files.

### Chaincode environment

When `up` starts the chaincode services, it passes them each variable of
its own environment whose name starts with `CHAINCODE_`, `SUBSTRATE_` or
`OTEL_`. These are the variables that substrate reads, for example
`CHAINCODE_OTLP_TRACER_ENDPOINT`, `CHAINCODE_LOG_LEVEL` and the
OpenTelemetry SDK's `OTEL_BSP_*` span batch settings. A compose file can
pass a variable only by name, so before this the chaincode got only the two
that `docker-compose-ccaas.yaml` names. A value that the compose file sets
wins.

`CHAINCODE_VERSION` and `CCID_*` are not forwarded: they are the builder's
own inputs, and `--cc-version` sets the image tag.

The variables must be in the builder container's environment.
`fabric-network-builder.sh` passes every `FNB_*`, `CHAINCODE_*`,
`SUBSTRATE_*` and `OTEL_*` variable of your shell, so a substrate setting
or hatch that you exported for something else (for example a
`SUBSTRATE_ALLOW_*` for tests) reaches the chaincode too; unset it first.
With `docker run`, pass each one with `-e NAME`. A changed value recreates
the chaincode containers at the next `up`, and a variable that is no longer
set is gone from them after it.

## Renewing certificates

`cert_expiries` prints the expiry of every certificate in a crypto-config tree.
`reissue` renews expiring **leaf** certificates (peer, orderer and user MSP
signcerts and TLS certs) in place, for cryptogen trees where the issuing CA
key is on the filesystem.

It re-signs each cert with the CA on disk. It keeps the node's key, the
subject and the extensions. Only the validity and the serial number change.
The MSP identity stays the same, so the ledger and the channel config need no
change: replace the files and restart the node.

```sh
# list each leaf cert's expiry and mark the expired ones (no changes)
fabric-network-builder reissue

# renew each expired cert, up to the CA's expiry
fabric-network-builder reissue --all-expired

# renew some nodes (short names match), TLS only, 2 years
fabric-network-builder reissue --node peer0 --node peer1 --type tls --days 730

# show what would change
fabric-network-builder reissue --all --dry-run
```

The new validity is never past the CA's expiry. `reissue` refuses when the CA
has expired (that needs a CA rotation and a channel config update) or when
the CA key is not on the filesystem (renew fabric-ca material with
`fabric-ca-client reenroll`). It keeps each replaced cert as `*.bak`, unless
you give `--no-backup`.

## Develop

```sh
make test            # go test ./...
make static-checks   # golangci-lint
make                 # build the image with ko (https://ko.build), as luthersystems/fabric-network-builder:latest
```

## Releasing

Releases are tags `vMAJOR.MINOR.PATCH` cut from `main`. Pushing a tag runs
`.github/workflows/release.yml`, which builds the amd64 and arm64
`luthersystems/fabric-network-builder` images with ko and pushes them and the
multiarch manifest to Docker Hub.

Cut a release with the `Release (tag)` workflow
(`.github/workflows/release-tag.yml`). It checks that the version is strictly
newer than the latest stable tag and that it runs on the latest `main`, writes
notes from the commits since that tag, and runs `gh release create` as the
Claude GitHub App, so the tag starts `release.yml` (a tag made with the default
`GITHUB_TOKEN` would not):

```sh
gh workflow run release-tag.yml -f version=vX.Y.Z -f dry_run=true  # preview
gh workflow run release-tag.yml -f version=vX.Y.Z
```
