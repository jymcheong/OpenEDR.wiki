# Code-Execution Model

Before we get into the details of how to use OpenEDR, we will need to cover a Code-Execution Model: 

![](img/codeExecution.png)

## Why

### Guides Implementation of Mitigation & Detection 

When I was leading a Test-&-Evaluation team, I noticed engineers were very fixated with malware in the forms of EXE & DLL. Some vendors are very good at Exploit Mitigation but do nothing if we abuse System Tools to evade Application Control & Anti-Virus. **Malicious Code-Execution are often chained together with one type leading to another.** **Skewed-focus on only a particular type or technique will result to gaps.**

### Reusable Mental Model 

This model worked for my Interns to PhD co-worker. All non-privileged file-writes to disk will result to executable-files owned by the current user. The term "Foreign" refers to files not deployed by IT department. File-ownership is something very basic but yet ignored; **if your user can modify programs, so can attackers.** *When it becomes much harder to run arbitrary compile files on a target, then attackers are forced to move on to the next type.*

 ["Living-off-the-Land" techniques](https://lolbas-project.github.io) are basically abuse of System Tools to achieve certain objectives (eg. establish Command-&-Control [C2] or encrypt victims' files). This type of Code-Execution has gain much traction due to reliability & repeatability across different Windows version. Security controls that block system tools are likely to create much support issues. Most system-admins tend to allow system tools to run unhindered since they are likely to use them for their tasks. 

Unless it is some form of Remote Code-Execution exploit, most attackers will reserve from using exploits until they have established system vulnerabilities (eg. after initial infiltration) because they are usually specific to system & environment.

### Avoid Misnomer/Confusion

When we say `Exploit` (Type 3), it means exploiting bugs to execute arbitrary codes which are typically smaller codes (eg. Shell-Codes) that retrieve & inject larger & more complex codes. Type 1 & 2 `abuses` System Features to achieve offensive objectives; **it's a feature, not a bug. It means we can't patch (the bugs) but at best disable the features that we don't need but can be abused.**



# OpenEDR vs Type 1 - 3 Code-Execution

With the Code-Execution model in mind, let's look how OpenEDR deal with the 3 types of Code-Execution.

## Type 1 - Foreign Compiled Files

OpenEDR makes no attempt to label a file as good or bad. **The idea is simple, in a managed environment with some form of centralised software deployment, make sure all executable-files have proper ownership.** All Window system files are typically owned by SYSTEM & TrustedInstaller. 3rd party (non-Microsoft) applications should be owned by Administrators-group. 

Why? 

* ALL non-privileged Code-Execution that executes-after-writing malicious payload will ALWAYS create files owned by the current user (assuming you are not running as Domain Adminstrator). 
* *By blocking Type 1 execution, it will disrupt a* **majority** *of file-based malware infiltrations & problems.*
* Adversaries are cornered to use file-less Type 2 & 3 without compiled files

OpenEDR handles Foreign Compiled-Files at two levels.

### Check File-Writes for files with .exe & dll extensions

This keeps the overall host agent CPU & I/O utilization lower than checking for each & every file writes. The agent uses native Windows Access-Control to deny CREATOR_OWNER file execution. *What if the attacker downloads as some other extension, rename & execute?*

### Check Every New Process Created

This is the 2nd layer of mitigation. When a process is launched, the agent will again check the file's ownership. If *Detect-Only mode* is not configured, OpenEDR agent will terminate the process & the event will be sent to the backend. *For Internet Kiosks* with hostnames that are prefixed with `WWW` (eg. WWW_PC1), the host agent will reboot the endpoint that is assumed to be installed with some roll-back mechanism to a clean state (eg. [Time Freeze](http://www.toolwiz.com/lead/toolwiz_time_freeze/) or [Deep Freeze](https://www.faronics.com/en-uk/products/deep-freeze/enterprise)).

## Type 2 & 3

These 2 types are common with weaponise contents/documents that are delivered to victims. For instance, Microsoft Office macro scripting allows launching of system tools or even directly writing to memory for further Code-Execution either by abusing more System Tools (Type 2) or exploiting specific bugs (Type 3). 

But System Tools can also be used by users (eg. Administrators or Power-users) too, how then can OpenEDR help analysts make better sense of system events?

### System Profiling

![](img/profiling.png)

OpenEDR profiles systems by:

1. Tracking the frequency of process lineage-sequence
2. Grouping similar process CommandLine-parameters
3. Labeling Before/After Explorer.exe session
4. Labeling Back/Foreground by linking anonymised input-actions to process

Profiling starts immediately after onboarding the first Windows endpoints to OpenEDR backend. 

### Process Lineage-Sequences

![](img/sequence.png)

The screenshot above is a snapshot of the server-console to illustrate a Windows 10 endpoint bootup sequence. *How is it useful?* Suppose after we profiled the system & switched to Detection mode, an attacker delivers a malicious Word document. All Word sequences that were profiled ended with `System... explorer.exe > winword.exe` but somehow, this document causes additional `... winword.exe > cmd.exe > powershell.exe..` & all subsequent child-processes are hidden processes (ie. type `AfterExplorerBackground`). 

Analyst reviewing such an alert now have reasons to conclude this could be a malicious document. S/he can further check the CommandLine parameters of all these child-processes & usually these processes will also likely trigger another alert related to unusual CommandLine. Which leads us to the next topic of how CommandLine analysis is related to System Abuse.

### CommandLine Parameters Grouping 

Parameters are defined during the launch of a program as options for specific processing. For instance, the path to the file to open or process, or an URL to fetch some contents. *In order to abuse System Tools, the attacker would usually resort to atypical/unusual parameters. Otherwise, usual parameters will cause system tools to do the usual processing, which is common in the population of endpoints.*

![](img/commandLines.png)

During the [`Profiling` stage](https://github.com/jymcheong/OpenEDR/blob/master/backend/startProfiling.js), any CommandLine strings that differs from existing ones will be subjected to grouping. Notice the 3 CommandLine strings look similar but not exactly the same. In these examples, the processes are related to Windows Update. When we switch to `Detection` mode, any process that uses an unique CommandLine that cannot be grouped with any of the existing groups will be labeled as `Unusual Commandline` & [alerted](https://github.com/jymcheong/OpenEDR/blob/master/backend/startDetection.js#L61).

### Alert on First-Sighting 

For Type 2 & 3 Code-Execution, OpenEDR alerts on First-Sighting of new Lineage-Sequence &/or CommandLine strings after the profiling stage. The Cast (ie. the programs) may differ, but the Plot (ie. offensive Modus Operandi) is often similar. 

From a Windows client-network into server zones, the infiltration typically starts with:

1. Malicious payloads sent to victims (or Patient-Zero) for the initial infiltration
2. With a Remote C2 session, find vulnerabilities to move laterally (eg. a vulnerable Windows Server)
3. Sent another payload via legit service port to cause Remote Code-Execution (eg. EternalBlue exploit)
4. Escalate privilege either by further exploits or getting hold of Domain Administrator accounts either from standard-user or local admin 

As such, OpenEDR will also [check for other indicators](https://github.com/jymcheong/OpenEDR/blob/master/backend/startDetection.js#L90):

* Is it a privileged process (*Privilege-Escalation*)? 
* Did it occur before Explorer (*Persistence*)?
* Any network communications (*External/Remote C2 or Lateral Communication*)?

At this point, an astute reader may wonder:

1. What if the network has already been compromised & we are also profiling the bad Sequences & CommandLine?
2. What if the attacker spoofs the processes?

I will cover these two questions in two separate wiki entries.