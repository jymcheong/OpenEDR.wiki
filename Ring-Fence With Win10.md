# Ring-Fencing Adversaries with Win10 Pro

My earlier entries discussed how OpenEDR can help you [stop Ransomware](https://github.com/jymcheong/OpenEDR/issues/9) & use deception within a fleet of purpose-built [Window kiosks that can auto-recover](https://github.com/jymcheong/OpenEDRclient/issues/8) upon reboot. This entry adapts from the earlier ones such that it can be used in a non-kiosks environment, like a typical office that connects to the Internet.

| What                                         | Why                                                          |
| -------------------------------------------- | ------------------------------------------------------------ |
| Sandbox feature within Win-10 Pro (& beyond) | Most malicious Code-Execution techniques become irrelevant, only concerned with advance Sandbox-Escape. |
| Host-process-level firewall rules            | Network-based Command-&-Control (or C2) will be disrupted even when escaped from sandbox. |
| OpenEDR                                      | Increase attack-effort with executable-file-based or abuse of system tools/features as with Living-off-the-Land offensive techniques for free.<br>Detect evasive techniques without rules. |
| Deception                                    | Divert adversaries away from the real-assets. Reliable detection without chasing detection rules/signatures. |

Let's look at the features with respect to the problems & compare:

![ringFenceCompare](img/ringFenceCompare.png)

> Defenders have to get it right all the time but Attackers just have to get in once...

# How...

To improve your defensive-posture, it is important to disrupt a wide-range of offensive techniques but maintain usability. Let's look at how... 

## Windows 10 Pro SandBox

The original use-case for the SandBox is to allow administrators to test programs safely. Using an administrator account on a terminal connected Internet is a really bad idea. 

So instead, let's:

* deploy SandBox centrally (eg. [using SCCM](http://www.systanddeploy.com/2019/06/deploy-windows-sandbox-through-sccm-for.html))
* run as [Standard-User](http://www.systanddeploy.com/2019/06/running-windows-sandbox-as-standard-user.html)
* create [a WSB configuration file](https://d3v.one/safe-browsing-with-the-windows-sandbox/) that will launch a SandBox instance that in turn auto-launch a browser when double-clicked
* map a host-folder if you allow downloads to be saved to host

Each WSB file is like a shortcut that can [define different configurations](https://techcommunity.microsoft.com/t5/windows-kernel-internals/windows-sandbox-config-files/ba-p/354902) for launch SandBoxes for different use-cases. 

### It's so obvious that it's pointless for Host-layer Deception

Unlike the earlier article on [Deceptive Internet Kiosk](https://github.com/jymcheong/OpenEDRclient/issues/8), *an attacker that somehow get into a Win10 SandBox will easily figure it out since there is only ONE user named* `WDAGUtilityAccount` within the Sandbox!

> It is either attacker knows how to break out of the SandBox or NOT. There are 3 scenarios: (1) Quit, (2) Continue in the Sandbox zone or (3) Break out of SandBox. If one don't have such skill, most likely s/he will leave because SandBox content is transient & users cannot save anything. 

But let's say the Threat Actor is really skilled, breaks out of Sandbox, what's next?

## Host Firewall Rule

It may seem like a complex thing to **limit at process-level** but actually *it is just a single rule if you are already using a web-proxy within your client-zone:*

![proxy4SandboxOnly](img/proxy4SandboxOnly.png)

For this simple test, `192.168.2.5:8000` can thought of as the web-proxy such that we can use the Internet within the SandBox but other processes within the host of the SandBox cannot reach the Internet.

> Even if somehow Code-Execution succeed in escaping the SandBox, establishing C2 with other process other than WindowsSandbox/Client.exe is unlikely with this single host firewall rule. 

## OpenEDR Host Defense

The installation steps are found @ https://github.com/jymcheong/OpenEDR/wiki/0.-Installation 

Let's say we allow downloading of files into mapped folder & the web-proxy is so badly configured that it doesn't even block executable files & scripts. 

TBC

## Deception 

TBC



# References

* http://www.systanddeploy.com/2019/06/running-windows-sandbox-as-standard-user.html
* http://www.systanddeploy.com/2019/06/deploy-windows-sandbox-through-sccm-for.html
* https://d3v.one/safe-browsing-with-the-windows-sandbox/
* https://techcommunity.microsoft.com/t5/windows-kernel-internals/windows-sandbox-config-files/ba-p/354902