# Malware Analysis and Digital Forensics Write-ups

Three reports covering static and dynamic malware analysis, reverse engineering and disk forensics. All three are based on training exercises with provided samples and evidence. The malware was handled only in virtual machines and is not included in this repo.

## Contents

| Report | Focus | Pages |
|---|---|---|
| [Malware Analysis 2.pdf](Malware_Analysis_2.pdf) | Full analysis of a macro-based dropper and its second-stage .NET keylogger | 37 |
| [Malware Analysis.pdf](Malware_Analysis.pdf) | Short triage reports on three different samples: a macro dropper, a .NET backdoor and a native Windows trojan | 22 |
| [Forensic Analysis.pdf](Forensic_Analysis.pdf) | Disk, memory and network forensics on an acquired E01 image, ending in a reconstructed attack timeline | 27 |

## 1. Macro dropper to .NET keylogger (`Malware Analysis 2.pdf`)

It follows one infection from start to finish:

1. **Static analysis:** a Word document with an auto-run VBA macro, found with `oleid`, `oledump` and `olevba`, then checked on VirusTotal.
2. **Dynamic analysis:** the macro runs a PowerShell chain and creates a scheduled task. I traced this with Process Monitor, Process Explorer and RegShot, and found a registry value holding a command that downloads the second stage.
3. **Second stage:** a .NET executable. I used PeStudio and FLOSS for strings and imports, then dnSpy to read the source. It installs a keyboard hook, hides its console window and sends captured keystrokes over HTTP POST.
4. **Deobfuscation:** the hard-coded strings are XOR-encoded. I wrote a short Python script to decode them.
5. **Output:** an indicators-of-compromise table, a risk assessment and recommendations.

Tools: oleid, oledump, olevba, VirusTotal, ProcMon, Process Explorer, RegShot, Wireshark, PeStudio, FLOSS, dnSpy, Python.

## 2. Three-sample triage (`Malware Analysis.pdf`)

Short reports on three samples, each with a description, damage potential and mitigations:

- **Sample 1:** a Word document with a VBA macro that decodes and writes an executable payload to disk.
- **Sample 2:** a .NET binary disguised with a `.bin` extension. Decompiled in dnSpy, it runs as a Windows service and executes attacker commands through a named pipe.
- **Sample 3:** a native Windows executable examined in Ghidra. It uses a mutex, drops a second program that mimics antivirus software, sets registry persistence and connects out over TCP. I simulated the network with FakeNet-NG to observe what it sent.

Tools: VirusTotal, oledump, PeStudio, dnSpy, Ghidra, FakeNet-NG, Wireshark.

## 3. Disk forensics (`Forensic Analysis.pdf`)

Analysis of a 20 GB E01 disk image, with a memory capture and a network capture, to rebuild what happened on a compromised Windows machine.

- Verified image and evidence hashes before starting.
- Built a timeline from the file system, Prefetch, Recycle Bin, web history and registry artifacts, covering download, execution, cleanup, persistence and later execution.
- Correlated the process in memory with its parent process and with network activity in the packet capture.
- Searched the pagefile for key indicators.
- Listed questions the evidence could not answer.

Tools: Autopsy, ewfmount, fls, mactime, RegRipper, strings, Volatility, Wireshark, FTK Imager logs.
