There is a Jupyterhub development container deployment web app running on the `fresh01.01101.dev` server at URL:

https://fresh01.01101.dev/jupyterhub-container-deploy

The app is running as `jupyterhub-deploy` system service. 

You can check on system service status with:

```bash
sudo systemctl status jupyterhub-deploy
```

You can stream live system service log updates to the console with:

```bash
sudo journalctl -u jupyterhub-deploy.service -f
```

The web app seems to run well the way it is currently set up, so try not to fiddle with (and possibly break) it.

The app code is under version control by GitHub repository:

https://github.com/UBC-FRESH/jupyterhub-container-deploy

There are a few base scripts in `/usr/local/bin` (which should be the default shell `PATH` so scripts can just be invoked by name) that we created to help manage the collection of containers. 

To list recent user activity for currently running containers, run `jupyterhub-container-activity` from the `ubuntu` root user account (or any other user with LXC command privileges):

```bash 
jupyterhub-container-activity
```

This will output something like:

```
ubuntu@FRST-FRM-4645B:~$ jupyterhub-container-activity
===== jupyterhub01 =====
-- Scanning most recent JupyterHub login summary --
Last 30 day(s) [Aug 16 18:36:34]: 1 unique user(s)
Last 7 day(s) [Aug 16 18:36:34]: 1 unique user(s)
Last 1 day(s) [Aug 16 18:36:34]: 1 unique user(s)

===== jupyterhub02 =====
-- Scanning most recent JupyterHub login summary --
Last 30 day(s) [Aug 16 18:33:39]: 1 unique user(s)
Last 7 day(s) [Aug 16 18:33:39]: 0 unique user(s)
Last 1 day(s) [Aug 16 18:33:39]: 0 unique user(s)

.
.
.

===== jupyterhub24 =====
-- Scanning most recent JupyterHub login summary --
Last 30 day(s) [Aug 16 18:19:26]: 3 unique user(s)
Last 7 day(s) [Aug 16 18:19:26]: 0 unique user(s)
Last 1 day(s) [Aug 16 18:19:26]: 0 unique user(s)
```

For example you can use this to determine if any running containers have been idle (and possibly stop or stop-and-archive the container via the command line or web app interface).  

Provide an optional container name argument to only check on a specific container:

```bash
ubuntu@FRST-FRM-4645B:~$ jupyterhub-container-activity jupyterhub01
===== jupyterhub01 =====
-- Scanning most recent JupyterHub login summary --
Last 30 day(s) [Aug 16 18:36:34]: 1 unique user(s)
Last 7 day(s) [Aug 16 18:36:34]: 1 unique user(s)
Last 1 day(s) [Aug 16 18:36:34]: 1 unique user(s)
```

To update system packages and re-link the GPUs for a container, run `jupyterhub-container-update` from the `ubuntu` root user account (or any other user with LXC command privileges):

```bash 
jupyterhub-container-update CONTAINERNAME
```

Important note: the older pattern of bind-mounting host NVIDIA libraries into the container (for example mounting `/usr/lib/x86_64-linux-gnu` and `/usr/bin/nvidia-smi` from the host) is no longer recommended. It can break basic package-management and shell tooling inside the container because those host files are read-only and can override the container's own libraries.

Use the newer container wiring documented here instead:

[[LXD GPU passthrough for JupyterHub containers]]
