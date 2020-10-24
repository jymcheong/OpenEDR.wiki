My earlier entries discussed how OpenEDR can help you [stop Ransomware](https://github.com/jymcheong/OpenEDR/issues/9) & use deception within a fleet of purpose-built [Window kiosks that can auto-recover](https://github.com/jymcheong/OpenEDRclient/issues/8) upon reboot. This entry adapts from the earlier ones such that *containment* can be used early (instead of post-breach) in a non-kiosks environment, like a typical office that connects to the Internet.

| What                                         | Why                                                          |
| :------------------------------------------- | :----------------------------------------------------------- |
| Sandbox feature within Win-10 Pro (& beyond) | Most malicious Code-Execution techniques & usual trickery for users become irrelevant, only concerned with Sandbox-Escape (subscribe to "Intelligence" for such techniques instead of random news). |
| Host-process-level firewall rules            | Network-based Command-&-Control (or C2) will be disrupted even when malicious Code-Execution occurs within the host (out of the sandbox). |
| OpenEDR                                      | Blocks executable-file-based & abuse of system tools/features as with Living-off-the-Land offensive techniques for free.<br>Detect evasive techniques without rules. |
| Deception                                    | Divert adversaries away from the real-assets. Reliable detection without chasing detection rules/signatures. |

Let's look at the features with respect to the problems & compare:

![ringFenceCompare](img/ringFenceCompare.png)

> Defenders & users have to get it right all the time but attackers just have to get in once...

To improve your defensive-posture, it is important to disrupt a wide-range of offensive techniques while maintaining usability. 

# How...

Let's look at how to use... 

## Windows 10 Pro SandBox

The original use-case is for administrators to test programs safely. Using an administrator account on a terminal connected Internet is a really bad idea. 

So instead, let's:

* deploy SandBox centrally (eg. [using SCCM](http://www.systanddeploy.com/2019/06/deploy-windows-sandbox-through-sccm-for.html))
* run as [Standard-User](http://www.systanddeploy.com/2019/06/running-windows-sandbox-as-standard-user.html)
* create [a WSB configuration file](https://d3v.one/safe-browsing-with-the-windows-sandbox/) that will launch a SandBox instance that in turn auto-launch a browser when double-clicked
* map a host-folder into the SandBox if downloads are allowed to save to host

Each WSB file is like a shortcut that can [define different configurations](https://techcommunity.microsoft.com/t5/windows-kernel-internals/windows-sandbox-config-files/ba-p/354902) for launching SandBoxes for different use-cases. 

### SandBoxes are obvious to attackers

Unlike [Deceptive Internet Kiosk](https://github.com/jymcheong/OpenEDRclient/issues/8) that fakes a Malware-Analysis Sandbox to deter, *an attacker within a Win10 SandBox can easily figure it out since there is only ONE user named* `WDAGUtilityAccount`. Simply with a native tool: `whoami.exe` through a remote C2 session!

> It is either attacker knows how to break out of the SandBox or NOT. When they realized they are in a Win10 Sandbox: (1) Quit, (2) Continue in the Sandbox or (3) Break out of SandBox. For the low-skilled, makes more sense to leave because SandBox contents are transient. There's only a short-time to decide because once it is closed, the C2 session is gone!

But let's say the Threat Actor is really skilled, breaks out of Sandbox or tricks user to run something within the host, what's next?

## Host Firewall Rule

It may seem like a complex thing to **limit at process-level** but actually *it is just a single rule if you are already using a web-proxy within your client-zone:*

![proxy4SandboxOnly](img/proxy4SandboxOnly.png)

For this simple test, I used `192.168.2.5:8000` as equivalent of a web-proxy, such that we can use the Internet within the SandBox but other host-processes cannot reach the Internet.

> Code-Execution may succeed in escaping the SandBox but establishing C2 with other process other than WindowsSandbox/Client.exe is unlikely due to this single host firewall rule. 

**By combining these two native security features together, we increased attack-factor without a budget that requires robbing a bank. A variety of malware, whether commodity or customized & offensive techniques become irrelevant but users still get to use the Internet!**

## OpenEDR Host Defense

The installation steps are found @ https://github.com/jymcheong/OpenEDR/wiki/0.-Installation 

Let's say downloading of files into mapped folder is allowed & web-proxy is so badly configured that it doesn't even block executable files & scripts. What's next after breaking out of SandBox?

| Possible Next-move for Attackers                             | Mitigation                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Download more files into Sandbox mapped folder, trick users to launch | * EXE/DLL files denied by OpenEDR after file-writes<br>* Office-Macros stripped & scripts are viewed instead of launched<br>* Even if `keepMacro` is enabled, child-processes from MS-Office apps are blocked either by Win10 ASR rules (pre-execute) or OpenEDR (post-execute) |
| Go fileless & inject into other Processes                    | * Hardware-based virtualization isolates SandBox from host<br>* Even if somehow successful, host-processes cannot reach the Internet due to firewall rule thus no C2 |

> Attack-factor is MUCH higher than typical office network that allows attackers to use compromised host as a pivot...

So far, everything is based on configuration of EXISTING mechanisms together with free OpenEDR! 

## Network Layer Deception 

*Your last line of defense should not depend on writing rules to figure out what you don't know* because if attackers managed to get this far, it means most of your conventional-detection-rules/sensors would have failed you. It's also safe to assume such Threat-Actors have the ability to disarm most host agents. 

> Even if you can't see their activities on the host, there's no running away from activities on the network that will give them away because "normal" users tend to use the network in a predictable manner!

*OpenEDR value-adds by providing [fore/background attributes to processes](https://github.com/jymcheong/OpenEDR/wiki/2.-Profiling-&-Threat-Hunting) such that analysts can quickly ascertain & discern covert activities from users' deliberate actions.*

# References

* http://www.systanddeploy.com/2019/06/running-windows-sandbox-as-standard-user.html
* http://www.systanddeploy.com/2019/06/deploy-windows-sandbox-through-sccm-for.html
* https://d3v.one/safe-browsing-with-the-windows-sandbox/
* https://techcommunity.microsoft.com/t5/windows-kernel-internals/windows-sandbox-config-files/ba-p/354902

