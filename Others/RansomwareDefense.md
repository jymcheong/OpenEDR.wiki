# TL;DR
* OpenEDR **blocks Ransomware without signatures**
* OpenEDR **maximises built-in security features without the learning-curve**

>All these for free! https://github.com/jymcheong/OpenEDR

# Problem
There are many variants of Ransomware but most of them have common characteristics:

|          Objectives          | Offensive Methods                                            |
| :--------------------------: | ------------------------------------------------------------ |
|       Payload Delivery       | Malicious email attachments &/or landing-web-pages, Mal-Ads, **R**emote **D**esktop **P**rotocol, USB drives... |
|    Initial Code-Execution    | Office-Macros (attachments), Exploit-Kits (usually malicious web links), Scripting to *Execute-After-Write*, DLL injections |
| Install Persistence/Backdoor | Modify startup shortcut links (LNK files) & registry-settings, [Living-off-the-Land techniques that abuse system-features/tools](https://lolbas-project.github.io) to persist after reboot |

## Most Ransomware are delivered to victims directly
The exception is using exposed RDP (or any other vulnerable service) ports found on the Internet as means to infiltrate & spread within the affected internal networks. 
>For obvious reason since threat-actors want the victims to pay-up. 

## More damage for Local-Administrator accounts 

* Most Ransomware incorporate **U**ser **A**ccess **C**ontrol bypasses because source-codes are freely available at sites like https://github.com/hfiref0x/UACME. 

* Many home-users are running as Local-Administrators when they are using the first user account created for them. 

>Bypass UAC allows malware to wipe Windows backup, making it irrecoverable.

## Initial Code-Execution runs in NON-privileged mode

Even for Local-Administrator (or LA) accounts. Few will `run-as Admin` for Browsers, MS-Word, Outlook... on a daily basis ;). 

>Malware tend to write more files for further execution & persistence. The files written by a non-privileged process will always be owned by the current-user .

Which is why Ransomware does not need privileged-rights to encrypt all files that belong to the users!

# Solution
If you still have security budget, good for your but if you don't, *what can OpenEDR do to protect against Ransomware?*

## Disrupt Initial Code-Execution
Code-Execution boils down to **Executable-File-Based & "File-less"** , without writing malicious *executable-files* to disk. You can find out more from [Cyren's write-up on Fileless Ransomware](https://www.infosecurityeurope.com/__novadocuments/483997?v=636650015234830000). The two most commonly used executable-file extensions are `.EXE` & `.DLL`. 

| Typical Approach & *Pain-points*                             | OpenEDR's Approach & *Advantage*                             |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| For File-Based malware, pay for signature-based-subscriptions which won't block customised malware. <br><br>_What if your environment is a "closed-network" or air-gapped?_<br><br>*Who will figure out Windows AppLocker or Software Restriction Policies so that there's no loop-holes?* | Initial Code-Execution running in non-privileged mode (eg. Winword, Browsers, Email apps...) will write the files that are owned by the user. If users can overwrite, so can attackers! <br><br>Conversely, we can use this file-ownership property to deny ANY malware that are delivered in a standard-user session._<br><br>OpenEDR denies any EXE/DLL files that user has write-access but allows executables that are owned by SYSTEM, TrustedInstaller or Administrators Group. <br><br>_*Easier to understand & manage, no need signature updates whatsoever. No more whack-a-mole game!* <br/><br/> |
| For "Fileless" malware, upgrade to another "Next-Gen" subscription if you have the budget. <br><br>_Otherwise, try to harden or restrict by meddling with Microsoft **G**roup-**P**olicy-**O**bjects.<br><br>Users waiting for IT to "sign" their office-macros?_ | * Allows Office-macro when created by user with MS-Office applications but _strip macros from files written by non-Office processes._<br><br>* Turns on Win-10 (Pro & beyond) [Attack-Surface-Reduction Rules upon OpenEDR installation](https://github.com/jymcheong/OpenEDRclient/issues/6), a safety layer for environments that want to keep Office-macros (without macro-stripping).<br><br>* Deny child processes created by Office applications. This is done at 2 layers with Win10, first by Microsoft ASR rules & [if evaded somehow](https://blog.sevagas.com/IMG/pdf/bypass_windows_defender_attack_surface_reduction.pdf), *OpenEDR will step in to terminate the child-process.*<br><br>* Associate commonly abused scripting file-extensions to *launch with notepad instead of executing the scripts when users double-click.*<br><br>* Deny LNK (shortcut) files that are not created from user's desktop session. One of the easiest & often used method to abuse System Tools for further Code-Execution (aka [Living-off-the-Land](https://lolbas-project.github.io)). <br><br>_Disrupting "Fileless" offensive methods without meddling with GPOs. Even junior staff can understand & deploy!_ |

# What's Next?

* Check out https://github.com/jymcheong/OpenEDR
* Next up, implement a *secure & auto-recover* endpoint zone with OpenEDR!

