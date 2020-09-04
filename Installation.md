# Overview

OpenEDR consists of 3 sub-systems:
* Windows host agents
* Backend database & analytic-scripts
* Frontend web-interfaces for alert response

# Installation Scenarios

Two common installation scenarios are as follows:

## Standalone Installation

For PoC, exploration or further development of OpenEDR. This assumes a **single computer** that could be running [Windows Sub-system For Linux](https://docs.docker.com/docker-for-windows/wsl/), Ubuntu or MacOS.

With a sudoer account, install the backend with: 

```bash
curl -L https://raw.githubusercontent.com/jymcheong/OpenEDR/master/install.sh |bash
```

Towards the end of the server-side installation, the console will show a line that looks something like: 

```powershell
$SFTPCONFURL='http://<YOUR_IP_ADDRESS>:8081/sftpconf.zip'; Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/jymcheong/openedrClient/master/install.ps1'))
```

You need an **ADMIN Powershell session** to run the 1-liner above on the Windows endpoints you want to monitor. In case you need this again, a directory named `clientinstall` is created at the same level as `openEDR`.

By default, the database & investigation web-interfaces are listening at `127.0.0.1:2480` & `8080` respectively. The next sections covers more complex installation that assume two network interfaces.

## Dual-Network Installation

This could be a Cyber-Range/Lab or even production environment such that there's a dedicated interface for SFTP event-transfer service, & an Out-of-Band (from the zone you wish to monitor) interface for the database & investigation frontend web-interfaces.

Follow through the standalone installation step as it will generate a `.env` that stores the frontend IP assignment. Before you proceed, it is good to check that the database is functional with:

`sudo docker logs -f orientdb --tail 100`

You should see something like:

```
...
Adding root & writer accounts...

OrientDB console v.3.0.33 - Veloce (build 6c2441f8caea107233fc5cf05ecf1458a5fd4d24, branch UNKNOWN) https://www.orientdb.com
Type 'help' to display all the supported commands.
Connecting to database [remote:localhost/DataFusion] with user 'root'...OK
Updated record(s) '[{count:1}]' in 0.569000 sec(s).

pid file detected, killing process
waiting for OrientDB server to shutdown
2020-09-04 03:32:08:403 INFO  {db=DataFusion} Starting database import [OConnectionBinaryExecutor]/orientdb/bin/shutdown.sh: 62: /orientdb/bin/shutdown.sh: ps: not found

2020-09-04 03:32:33:792 WARNI Received signal: SIGTERM [OSignalHandler]
2020-09-04 03:32:33:792 INFO  OrientDB Server is shutting down... [OServer]
2020-09-04 03:32:33:793 INFO  Shutting down listeners: [OServer]
2020-09-04 03:32:33:793 INFO  - ONetworkProtocolBinary /0.0.0.0:2424: [OServer]
2020-09-04 03:32:33:794 INFO  - ONetworkProtocolHttpDb /0.0.0.0:2480: [OServer]
2020-09-04 03:32:33:794 INFO  Shutting down protocols [OServer]rm: cannot remove '/orientdb/bin/orient.pid': Permission denied

=======================================
root password: WWeVH9twhZbgwmvR
=======================================


2020-09-04 03:32:33:798 INFO  Shutting down plugins: [OServerPluginManager]
2020-09-04 03:32:33:801 INFO  - studio [OServerPluginManager]
2020-09-04 03:32:33:801 INFO  - custom-sql-functions-manager [OServerPluginManager]
2020-09-04 03:32:33:802 INFO  - script-interpreter [OServerPluginManager]
2020-09-04 03:32:33:802 INFO  - etl [OServerPluginManager]
2020-09-04 03:32:33:802 INFO  Shutting down databases: [OServer]
2020-09-04 03:32:33:803 INFO  Orient Engine is shutting down... [Orient]
           .                                          
          .`        `                                 
          ,      `:.                                  
         `,`    ,:`                                   
         .,.   :,,                                    
         .,,  ,,,                                     
    .    .,.:::::  ````                                 :::::::::     :::::::::   
    ,`   .::,,,,::.,,,,,,`;;                      .:    ::::::::::    :::    :::  
    `,.  ::,,,,,,,:.,,.`  `                       .:    :::      :::  :::     ::: 
     ,,:,:,,,,,,,,::.   `        `         ``     .:    :::      :::  :::    
```

The root password for `OrientDB:DataFusion` is dynamically generated & never hard-coded for both `root` & `writer` users. The former is used for your database administration & latter account is used by the analytic & frontend controller scripts. 

For your convenience, there is a helper script to get into OrientDB console under `openEDR/backend/exportScripts/console.sh` 

### Modify .env to reassign FRONTEND_IP

[installcontainers.sh](https://github.com/jymcheong/OpenEDR/blob/master/installcontainers.sh#L39) will assign `FRONTEND_IP=127.0.0.1` into `openEDR/.env` by default, which is reasonable on a development or test machine to restrict access to the database & investigation interfaces. For production or a Cyber-Range environment, we should be using a separate interface not accessible to the network that you are monitoring.

1. Change `127.0.0.1` to the desired IP address in `openEDR/.env`
2. Run `sudo docker-compose down`
3. Run `sudo docker-compose up -d`
4. Visit http://THE_NEW_IP:2480 for OrientDB web-interface
5. Visit http://THE_NEW_IP:8080 for Monitoring & Response web-interface

Feel free to use reverse-proxy like Nginx or the likes for fancy domain names & TLS encryption.