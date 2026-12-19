# The network on a local k3d cluster

`make k3d-up` runs the Fabric network on a local Kubernetes cluster with the
same mars Ansible roles, Helm charts and Fabric scripts that deploy our
networks on EKS. A chart, role or script that fails on a real cluster fails
here the same way, and you can debug it with kubectl on your laptop. It needs
Docker and [k3d](https://k3d.io), and no cloud account.

```sh
make k3d-up      # build this image, then cluster, crypto material, network
make k3d-check   # every peer on the channel, chaincode committed
make k3d-down    # delete the cluster and the work directory
```

The targets run `k3d/k3d.sh`, which has more commands (`k3d/k3d.sh` with no
arguments lists them). `up` takes about 5 minutes for the default network:
3 Raft orderers, one org with a CA and one peer, channel `luther`, and the
substrate chaincode as a service (CCaaS).

## Why

`fabric-network-builder up` runs the network in Docker Compose. That is quick,
but none of it is what a deployed network runs, so a change to a mars role, a
chart or a Fabric script was first run on a test cluster in the cloud. k3d
runs k3s, a small certified Kubernetes, in Docker, so the charts, the scripts
and the chaincode lifecycle run on a real Kubernetes API, and the local
network has the shape of a deployed one: the same pods, Services, names and
TLS.

k3d was picked over kind and minikube because a k3s node is one container
that starts in seconds and comes with a default storage class (local-path),
and because the cluster has its own Docker network: the mars container joins
it, so the roles reach the API server by name with no port mapping.

## Who does what

- **This repository** makes the cluster and the network's crypto material and
  channel genesis block (`ansible-vars --generate-from`), from
  `inventories/k3d/group_vars/all/env.yaml`, the same file the plays read, so
  the material always fits the network. ui-core runs the same builder command
  for a deployed network. It then runs the mars image on the cluster.
- **mars** is the source of truth for the deploy. Its `local/k3d` plays
  (`fabric.yaml`, `phylum.yaml`) call only the roles a deployed network runs,
  with the same arguments, and its `local/k3d/local.yaml` holds the values
  that make them run on k3d instead of EKS. They ship in the mars image at
  `/opt/mars/local/k3d` (mars v0.154.0 and later), so a mars release carries
  roles and plays that match.

| On EKS | On k3d | Where |
|---|---|---|
| EKS login, kubectl and helm installed on the bastion | `mars_local: true`; the image's kubectl and helm, `KUBECONFIG` from k3d | mars `local.yaml` |
| Fabric scripts staged on the bastion | run from the roles (`k8s_fabric_scripts_dir`) | mars `local.yaml` |
| gp2 volumes that Terraform makes, bound by label | k3s's local-path class; `mars_local` drops the label selectors | mars `local.yaml` |
| Pods pinned to zones | one node; `mars_local` drops the zone nodeSelector | mars `local.yaml` |
| external-dns publishes `orderer0.<domain>` etc. | mars's `k8s_coredns_config` rewrites the names to the Services | mars `local.yaml`, `fabric.yaml` |
| Crypto material made by ui-core with this builder | the same `ansible-vars --generate-from` | `k3d.sh crypto` |

k3s re-applies its own CoreDNS manifest when its ConfigMap changes, which
would undo `k8s_coredns_config`, so `k3d.sh cluster` puts a `.skip` file
beside that manifest.

The network's size, domain and versions are in `env.yaml`, in the keys
ui-core writes for a deployed network (`num_orgs`, `num_peers`,
`num_orderers`, `k8s_fabric_network_domain_root`, `k8s_fabric_version`, ...).
`crypto` refuses to run when the size or domain changed since the material
was made, because the builder keeps existing material (run `down` first).

## Settings

- `MARS_IMAGE` picks the mars image (default `luthersystems/mars:latest`) and
  `FNB_IMAGE` the builder image (default
  `luthersystems/fabric-network-builder:latest`, which `make k3d-up` builds).
  The plays ship in the mars image from v0.154.0. Until that release, set
  `MARS_DEV_ROOT` (below); `up` stops before it makes a cluster when the
  image has no plays. Docker does not pull `latest` again by itself, so run
  `docker pull luthersystems/mars:latest` after a mars release.
- `MARS_DEV_ROOT=<mars checkout>` mounts that checkout's `ansible-roles`,
  `ansible-plugins` and `local/k3d` over the image's, to test a mars change on
  a local network. mars's CI runs this script that way.
- `k3d.sh phylum ZIP [VERSION]` installs a phylum and puts it in service with
  the `shiroclient_cli` and `shiro_phylum_init` roles. With no license the
  shiroclient runs in substrate's demo mode, as the sandbox compose network
  does without one: the network stops after 1,500 blocks or 7 days.
- `k3d.sh monitoring` installs Prometheus (mars's `prometheus` role, with
  no remote write) and Grafana 12 with mars's dashboards, by mars's
  `monitoring.yaml`. Open Grafana with
  `k3d.sh kubectl -n grafana port-forward svc/grafana 3000:80`
  (admin/admin). Behind an HTTPS proxy, set `K3D_HTTPS_PROXY` (and
  `K3D_CA_BUNDLE`) so the play can fetch the charts.
- `k3d.sh playbook FILE [FLAGS]` runs a playbook under `K3D_PROJECT` with the
  same inventory, cluster and crypto material, for example an upgrade test.
  FLAGS are mars's `ansible-playbook` flags (`-v`, `--check`). mars takes no
  `-e`, and `--tags` skips the untagged kubectl setup the Fabric roles need.
- `k3d.sh kubectl ...` runs kubectl against the cluster.

## From an app repository

An app repository runs its own services on the network with
`K3D_PROJECT=<dir> k3d.sh ...`: `<dir>/inventories/k3d` is the inventory (its
`group_vars/all/env.yaml` sets the network, as here) and `playbook F` runs
`<dir>/F`, for example a play of mars's `umbrella` role with the app's chart
values. Commit `<dir>/inventories/k3d/group_vars/all/generated/` with a
README, as here: the script mounts the crypto material and mars's local
settings there, and the inventory's own files that sort after `generated`
override them. luthersystems/sandbox's `make up` is the example.

## In a container

A cluster inside another container (a cloud dev box, some CI runners) may need
two more settings, which `K3D_NESTED=true` adds:

- `--kubelet-arg=fail-cgroupv1=false`: kubelet 1.35 refuses to start on a
  cgroup v1 host otherwise.
- `nested/restrict-oom-score-adj.toml`: where the container may not lower
  `oom_score_adj`, no pod starts (runc: `failed to update
  /proc/self/oom_score_adj: Permission denied`). The drop-in makes containerd
  clamp the value.

Behind an HTTPS proxy that re-signs traffic, set `K3D_CA_BUNDLE` to the
proxy's CA bundle so the node can pull images. `K3D_CREATE_ARGS` passes any
other `k3d cluster create` arguments.
