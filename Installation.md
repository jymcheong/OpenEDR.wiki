# Overview

OpenEDR consists of 3 main sub-systems:
* Windows host agents
* Backend database & analytic-scripts
* Frontend web-interfaces for alert response

# Installation Scenarios

A few common installation scenarios are as follows:

## Standalone Installation

For PoC or just exploration. This assumes a **single computer** that could be [Windows Sub-system For Linux](https://docs.docker.com/docker-for-windows/wsl/), Ubuntu or MacOS.

With a sudoer account, install the backend with: 

```bash
curl -L https://raw.githubusercontent.com/jymcheong/OpenEDR/master/install.sh |bash
```

Towards the end of the server-side installation, the console will show a line that looks something like: 

```powershell
$SFTPCONFURL='http://<YOUR_IP_ADDRESS>:8081/sftpconf.zip'; Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/jymcheong/openedrClient/master/install.ps1'))
```

You need an **ADMIN Powershell session** to run the 1-liner above on the Windows endpoints you want to monitor. In case you need this again, a directory named `clientinstall` is installed at the same level as `openEDR` which stores both the backend & frontend for OpenEDR.

