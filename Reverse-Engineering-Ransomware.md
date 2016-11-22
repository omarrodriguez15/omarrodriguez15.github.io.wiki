## Introduction 


## Plan of Attack  
Plan to utilize powershell scripts to monitor directories, services, and process. One other tool to monitor network activity such as a network sniffer or something like ProcMon which is a process monitor.  

## Ransomware Weaknesses
most ransomware packets behave the same. They install in that same directories. They execute through the same paths. They set the same registry keys. They also have a similar naming convention.

## Ransomware strengths
Many of these malware packets have evolved to combat people reverse engineering them and finding there weaknesses. This is because many of these malware creators don't have other jobs or out side sources of income. These attacks bring in large amounts of income so the more robust their malware is the more uptime and cash flow the attacks will have.

## Honey Pot  
The honey pot approach is what you would think it is. You find something that you know the malware is searching for and you intentionally leave it vulnerable to watch and monitor it. This a very useful and common tactic used in both computing and in other fields such as law enforcement.

## Tools
* PowerShell  
* VmWare  
* ProcMon(process Monitor)
* Process Explorer
  Bullseye can be used to find where a targeted process is 
Verified signer columns
and options>verify all image signatures
Check for unverified
* Underlie utility  

## Misc
Look for suspicious urls  
search strings for Packers such as UPX0 UPX1( most common packers) or  
unsigned or verified signatures  

#### The following techniques can be used to detect if a sample is running inside a VM.

Timing Based.
Artifacts based.
Timing based detection

“The Time Stamp Counter (TSC) is a 64-bit register present on all x86 processors since the Pentium. It counts the number of cycles since reset”. (Wikipedia)

If the code is being emulated then, there will be change in the time stamp between.

The Result in stored in EDX:EAX format

Now the time difference in a real host machine would be usually less than 100, but if the code is emulated the difference will be huge.  
(http://resources.infosecinstitute.com/anti-debugging-and-anti-vm-techniques-and-anti-emulation/)
(https://www.fireeye.com/blog/threat-research/2011/01/the-dead-giveaways-of-vm-aware-malware.html)
(http://www.antiy.net/p/anti-virtual-machine-and-anti-sandbox-in-malware/)
(https://blog.malwarebytes.org/tag/anti-vm/)

## Links
[Malware methodology](https://zeltser.com/reverse-engineering-malware-methodology/)  
 
[Honeypot](https://www.honeynet.org/project)
