# One-time Fix Option
:bulb: The idea is to use an online scan tool to find false positive detections and white-list a new version of the file(s) before publishing.
## High level process
1. Scan the new file version with VirusTotal https://www.virustotal.com/en/
2. For every detection submit a "false positive report" to the anti-virus vendor
3. Update vendor info for future reference
  
:exclamation: This process takes time and not all vendors have a good option for submitting

## Detailed results for "Obsidan-Qt for Windows, v1.0.0.6"
| Engine  | Scan Results | Action Taken | White-listed | 
| ------------- | ------------- | --- | :---: |
| AegisLab  | Troj.W32.Ircbot!c  | :e-mail: [support@aegislab.com](mailto:support@aegislab.com) | :x: |
| AhnLab-V3  | Malware/Gen.Generic.C2129630  | :e-mail: [v3sos@ahnlab.com](mailto:v3sos@ahnlab.com) | :white_check_mark: |
| CAT-QuickHeal  | Trojan.IRCbot  | :e-mail: [viruslab@quickheal.com](mailto:viruslab@quickheal.com)  | :x: |
| eGambit  | malicious_confidence_93%  | :link: [False Positive Request](https://tehtris.com/egambit_fp.php)  | :x: |
| Ikarus  | Trojan.Win32.IRCBot  | :e-mail: [probe@ikarus.at](mailto:probe@ikarus.at)  | :white_check_mark: | 
| Kaspersky  | Trojan.Win32.IRCbot.awlu  | :link: [Virus Desk](https://virusdesk.kaspersky.com/)  | :white_check_mark: |
| McAfee  | Artemis!85A1A0055D26  | :link: [Artemis Discussion](https://community.mcafee.com/community/security/malware_discussion/artemis)  | :white_check_mark: | 
| McAfee-GW-Edition  | Artemis  | :link: [Artemis Discussion](https://community.mcafee.com/community/security/malware_discussion/artemis)  | :white_check_mark: |
| Symantec  | WS.Reputation.1  | :link: [Report False Positive](https://submit.symantec.com/false_positive/)  | :white_check_mark: | 
| Tencent  | Win32.Trojan.Ircbot.Ebgr  | N/A  | :x: | 
| TrendMicro-HouseCall  | Suspicious_GEN.F47V0903  | :link: [Re-Classify Request](https://www.trendmicro.com/en_us/about/legal/detection-reevaluation.html)  | :white_check_mark: |
| ZoneAlarm  | Trojan.Win32.IRCbot.awlu  | :link: [Virus Desk](https://virusdesk.kaspersky.com/)  | :white_check_mark: |

## Additional Resources
https://www.virustotal.com/en/about/credits/  
https://www.techsupportalert.com/content/how-report-malware-or-false-positives-multiple-antivirus-vendors.htm  
https://www.opswat.com/blog/what-do-i-do-if-engine-detects-my-safe-file-threat

# Long Term Solution
1. Obsidian ![](https://github.com/obsidianproject/Obsidian-Qt/blob/master/src/qt/res/icons/obsidian16.png?raw=true) Developers can register with major antivirus vendors to avoid false positive detections.
> https://usa.kaspersky.com/partners/whitelist-program  
> https://www.avg.com/en-us/whitelist

2. Request additional info about VirusTotal Monitor https://www.virustotal.com/en/about/contact/
> VirusTotal does offer a premium file detection monitoring service (VirusTotal Monitor) that acts as an early warning system about false positives. Files submitted to your premium account are periodically scanned with antivirus' latest signature sets, informing you immediately whenever any product flags any of your files as malicious. Should you be interested in receiving more information on this service do not hesitate to contact us.

# How the Community:rocket: can help

Many Antivirus vendors offer better false positive submission options to their customers.  
If you have an account, please let the Obsidian Developers know! [https://twitter.com/obsidiancrypto](https://twitter.com/obsidiancrypto)