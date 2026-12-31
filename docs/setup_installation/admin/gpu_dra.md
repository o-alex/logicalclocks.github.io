---
description: Run the GPUs of a Hopsworks cluster through the NVIDIA DRA driver, and switch a running cluster in either direction
---

# GPUs with Dynamic Resource Allocation { #gpu-dra }

Kubernetes Dynamic Resource Allocation (DRA) lets a driver publish its devices and lets pods claim them.
The NVIDIA DRA driver can take over a cluster's GPUs from the NVIDIA GPU Operator's device plugin.
Pods that request `nvidia.com/gpu` keep running: from Kubernetes 1.36 the `DRAExtendedResource` feature hands those requests to the DRA driver, through the DeviceClass `gpu.nvidia.com`.

Hopsworks workloads keep requesting `nvidia.com/gpu`, so jobs, notebooks, Ray clusters and model deployments need no change.
DRA is optional and off unless you install the driver.
Until the Hopsworks UI reads GPU inventory from DRA, keep a cluster whose users rely on the Hopsworks GPU counts on the device plugin (see [Limits][gpu-dra-limits]).

## Requirements { #gpu-dra-requirements }

- Kubernetes 1.36 or later, on the API server and on every GPU node's kubelet.
- kubeadm, K3s or RKE2.
  OpenShift is not supported yet.
- The NVIDIA GPU Operator, which installs the GPU driver and container toolkit the DRA driver uses.
- The NVIDIA DRA driver 25.12.0, which the chart's `dra-driver.sh` installs.
- `kubectl`, `helm` 3.20 or later, `jq` and `yq` v4 where you run the script, with a kubeconfig that can create pods, patch nodes and their status, and evict pods.

The Hopsworks chart refuses to install or upgrade when the DeviceClass `gpu.nvidia.com` exists and Kubernetes, or the kubelet of a node labelled `nvidia.com/dra-kubelet-plugin=true`, is older than 1.36.
To render offline with `helm template`, set `hopsworks.dra.enforcePrerequisiteCheck=false`.

## Kubelet versions { #gpu-dra-kubelet-versions }

| Kubelet | Pods requesting `nvidia.com/gpu` on a DRA node |
| --- | --- |
| Older than 1.36 | Refused by the chart and by `dra-driver.sh`: these requests do not reach DRA devices |
| 1.36, 1.37 | Run. A node switched from the device plugin needs a reset of the kubelet's device manager state, which `switch-on` does |
| 1.38 | Run with no reset, but not supported yet: the Hopsworks chart does not install on Kubernetes 1.38 |

## What changes for running workloads { #gpu-dra-workloads }

- Pod specs stay the same.
- Every pod on a GPU node restarts once, because the switch drains the node.
  Changing the GPU Operator's driver manager settings afterwards, for example adding `NODE_LABEL_FOR_GPU_POD_EVICTION=nvidia.com/dra-kubelet-plugin` as NVIDIA recommends for DRA, rolls the GPU driver on each node, and its GPU pods restart again.
- A pod without a controller, such as a bare `kubectl run` pod, blocks the switch: the script lists it and stops before changing anything.
- Only whole GPUs, requested by count, go through `nvidia.com/gpu`.
  Fractions, MIG profiles and time-slicing are not covered.

## Install on a GPU Operator without its device plugin { #gpu-dra-install }

On a GPU Operator installed with `devicePlugin.enabled: false` from the start, install the driver on the GPU nodes:

```sh
helm pull --untar <repo>/hopsworks --version <version>
bash hopsworks/charts/hopsworks/files/dra-driver.sh --all install
bash hopsworks/charts/hopsworks/files/dra-driver.sh --all --smoke verify
```

A GPU Operator whose device plugin ran on the nodes, even with no GPU workload, leaves `nvidia.com/gpu` in their status: follow [Switch a running cluster to DRA][gpu-dra-switch-on] instead.

`--all` selects every node labelled `nvidia.com/gpu.present=true`; give `--node <name>` once per node to pick them yourself.
`install` labels the nodes `nvidia.com/dra-kubelet-plugin=true`, installs release `nvidia-dra-driver-gpu` in namespace `nvidia-dra-driver-gpu`, and waits until every node publishes a ResourceSlice.
`--smoke` runs a pod requesting `nvidia.com/gpu: 1` on every node.

## Switch a running cluster to DRA { #gpu-dra-switch-on }

```sh
bash hopsworks/charts/hopsworks/files/dra-driver.sh --all install
bash hopsworks/charts/hopsworks/files/dra-driver.sh --all --disable-device-plugin --smoke switch-on
```

With the device plugin running, `install` installs the release but labels no node, so the DRA driver does not run on the GPU nodes yet.
Both would offer the same GPUs, and a pod claiming a GPU could be given one a running pod already uses.
`switch-on` then checks every node before it changes any:

- the kubelet is 1.36 or later, and the distribution is kubeadm, K3s or RKE2
- on a node already labelled `nvidia.com/dra-kubelet-plugin=true`, the DRA driver runs and the node publishes a ResourceSlice
- no pod without a controller runs on the node
- the device plugin is off, or `--disable-device-plugin` is given and the GPU Operator is release `gpu-operator/gpu-operator` (`--gpu-operator-release` to change it); a GPU Operator installed by NVIDIA Run:ai or by another release is refused

It then cordons every node that ran the device plugin, labels the nodes and waits until each publishes a ResourceSlice, turns the device plugin off, and per node:

1. Drains the node, without `--force`.
   A PodDisruptionBudget that blocks the drain stops the script after `--drain-timeout` (default `10m`), with the node cordoned and otherwise unchanged, and the script names the budget.
   Run it again once the budget allows the eviction.
2. Resets the kubelet's device manager state, through a short-lived privileged pod on the node: it stops the kubelet, moves `/var/lib/kubelet/device-plugins/kubelet_internal_checkpoint` aside, starts the kubelet, and removes `nvidia.com/gpu` from the Node status.
3. Checks the node again, with `--smoke` runs a GPU pod, and uncordons the node.

A node the script found cordoned stays cordoned.
Running `switch-on` again on a switched cluster changes nothing.

Without `--disable-device-plugin` the script stops and prints the command that turns the device plugin off, for whoever owns the GPU Operator.

The flags patch the GPU Operator's ClusterPolicy directly, so the next `helm upgrade` of the GPU Operator turns the device plugin back on unless its values say otherwise.
Set `devicePlugin.enabled: false` in the GPU Operator's values while DRA is on, and remove it when you switch back.

## Switch back to the device plugin { #gpu-dra-switch-off }

Stop every pod that uses a ResourceClaim on the GPU nodes first: the script refuses while one runs, and lists them.
Then:

```sh
bash hopsworks/charts/hopsworks/files/dra-driver.sh --all --enable-device-plugin --smoke switch-off
```

The switch is cluster-wide, so `switch-off` takes `--all`, every node labelled for DRA.
It cordons and drains the nodes while the DRA driver still runs, removes the DRA driver from them, turns the device plugin on, and per node removes the DRA driver's files from the node, checks that `nvidia.com/gpu` is allocatable, and uncordons it.
An interrupted run leaves the nodes cordoned; run it again to finish.
It then uninstalls release `nvidia-dra-driver-gpu`, its namespace and its CRDs.

## Kueue { #gpu-dra-kueue }

Kueue refuses a workload whose ResourceClaim names a DeviceClass its configuration does not map.
While the DeviceClass `gpu.nvidia.com` exists, `upgrade-kueue.sh` maps it to the resource `nvidia.com/gpu`, so GPUs requested by count and GPUs claimed through DRA share the `nvidia.com/gpu` quota of the ClusterQueues.
`dra-driver.sh` runs `upgrade-kueue.sh upgrade` after `install` and after `switch-off` when release `kueue` exists; `--skip-kueue` leaves Kueue alone.
The mapping looks like this in the Kueue manager configuration:

```yaml
resources:
  deviceClassMappings:
    - name: nvidia.com/gpu
      deviceClassNames:
        - gpu.nvidia.com
```

A mapping for `gpu.nvidia.com` that you set yourself is left alone.
When another mapping already uses the name `nvidia.com/gpu` for other DeviceClasses, the script stops and leaves the configuration unchanged: add `gpu.nvidia.com` to that mapping's `deviceClassNames` and run it again.

## Argo CD and Flux { #gpu-dra-gitops }

With `--argocd <hopsworks chart directory>`, the script manages release `nvidia-dra-driver-gpu` as an Argo CD Application of its own (`--argocd-project`, default `default`).
With `--gitops`, Flux owns it: the script writes the HelmRelease to `--out-dir` for you to commit, then waits up to `--timeout` for Flux to run it.
Both options are passed on to `upgrade-kueue.sh`.

## Kyverno and Pod Security { #gpu-dra-admission }

The DRA kubelet plugin and the script's node pod run privileged in namespace `nvidia-dra-driver-gpu`.
Exempt that namespace from Kyverno policies and Pod Security admission that refuse privileged pods, as for the GPU Operator's namespace.

## Air-gapped clusters { #gpu-dra-airgap }

The driver image comes from `nvcr.io/nvidia/k8s-dra-driver-gpu`.
Give `--values <file>` with `image.repository` and `imagePullSecrets` pointing at your registry, and `--chart-repo` for a mirror of the NVIDIA Helm repository.
The script's node and smoke pods use the image the DRA driver already runs, so they pull nothing new.

## Limits { #gpu-dra-limits }

- Until Hopsworks reads GPU inventory from DRA, the GPU counts in the Hopsworks UI are wrong on a DRA cluster: the compute panel shows no free GPU and the terminal's GPU option is hidden.
  GPU workloads that request a GPU still run.
- Hopsworks requests GPUs by count; GPU types are not selectable through DRA yet.
- The switch is cluster-wide.
- Kueue quotas per GPU type are not covered.
