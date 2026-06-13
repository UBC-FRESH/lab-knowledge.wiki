# LXD GPU passthrough for JupyterHub containers

This page documents the currently working GPU wiring pattern for the JupyterHub LXD containers on `fresh01.01101.dev`.

## Why this changed

The older approach mounted host NVIDIA files directly into each container, for example:

- `/usr/lib/x86_64-linux-gnu`
- `/usr/bin/nvidia-smi`
- `/dev/nvidiactl`

That did make the GPU visible, but it also caused real problems inside the container:

- `apt` and `dpkg` updates could fail or leave the container in a half-configured state
- normal programs such as `awk` could stop working because the host library mount overrode container libraries
- `/usr/bin/nvidia-smi` could appear as a host-owned bind mount or even an empty leftover file

The better pattern is:

- keep the LXD `gpu` device
- do **not** bind-mount host driver libraries or binaries into the container
- install the matching NVIDIA userspace package inside the container itself

## Correct pattern

The container should keep this kind of LXD device configuration:

```yaml
devices:
  eth0:
    name: eth0
    network: lxdbr0
    type: nic
  gpu:
    type: gpu
  root:
    path: /
    pool: default
    type: disk
```

It should **not** have these extra devices:

- `nvidia-lib`
- `nvidia-libs`
- `nvidia-smi-bin`

## How to patch an existing container

On the host, remove the old NVIDIA bind mounts:

```bash
lxc config device remove CONTAINERNAME nvidia-smi-bin
lxc config device remove CONTAINERNAME nvidia-libs
lxc config device remove CONTAINERNAME nvidia-lib
```

Then start the container if needed:

```bash
lxc start CONTAINERNAME
```

If the container package database is in a broken or half-configured state, repair it first:

```bash
lxc exec CONTAINERNAME -- bash -lc 'DEBIAN_FRONTEND=noninteractive apt-get --fix-broken install -y'
```

Refresh apt metadata:

```bash
lxc exec CONTAINERNAME -- bash -lc 'apt-get update'
```

Install container-local NVIDIA userspace. The package branch must match the host driver branch. On this server, the working branch is currently `595`:

```bash
lxc exec CONTAINERNAME -- bash -lc 'DEBIAN_FRONTEND=noninteractive apt-get install -y nvidia-utils-595'
```

That will also pull in the matching `libnvidia-compute-595`, `nvidia-firmware-595-*`, and `nvidia-kernel-common-595` packages inside the container.

## How to patch the base template

To make future spawned containers inherit the fix, patch `jh-template` instead of fixing containers one by one:

```bash
lxc config device remove jh-template nvidia-smi-bin
lxc config device remove jh-template nvidia-libs
lxc config device remove jh-template nvidia-lib
lxc start jh-template
lxc exec jh-template -- bash -lc 'apt-get update'
lxc exec jh-template -- bash -lc 'DEBIAN_FRONTEND=noninteractive apt-get install -y nvidia-utils-595'
lxc stop jh-template
```

## Verification

Check that `nvidia-smi` exists inside the container and is the container-owned binary, not a host bind mount:

```bash
lxc exec CONTAINERNAME -- bash -lc 'ls -l /usr/bin/nvidia-smi'
```

Check GPU visibility:

```bash
lxc exec CONTAINERNAME -- bash -lc 'nvidia-smi'
```

Also verify that a regular user can access the GPU:

```bash
lxc exec CONTAINERNAME -- bash -lc 'u=$(getent passwd | grep "/home/" | cut -d: -f1 | head -n 1); echo user=$u; su -s /bin/bash -c '\''nvidia-smi >/dev/null 2>&1; printf "rc=%s\n" "$?"'\'' "$u"'
```

Expected result: `rc=0`.

## Symptoms that usually mean the old broken pattern is still present

- `awk: error while loading shared libraries: libsigsegv.so.2: cannot open shared object file`
- `apt` or `dpkg` errors during package upgrades inside the container
- `nvidia-smi` works as `root`, but normal package-management inside the container is unstable
- `ls -l /usr/bin/nvidia-smi` shows suspicious ownership or mode, or the file is empty

## Containers already patched with this pattern

As of June 2026, this pattern was applied successfully to:

- `jupyterhub05`
- `jupyterhub11`
- `jupyterhub23`
- `jh-template`

Future containers cloned from `jh-template` should inherit the fixed setup automatically.
