# 🖥️ CEH v13 – System Hacking

> **Certified Ethical Hacker (CEH) v13 | Practical Notes & Hands-on Writeups**

---

# 📌 1. Introduction to System Hacking

System Hacking is the process of identifying and testing security weaknesses in computer systems and operating systems that could potentially be exploited by an attacker to gain unauthorized access, obtain higher privileges, maintain access, or access sensitive information.

During a system hacking assessment, an ethical hacker evaluates how an attacker might compromise a system and examines the security controls that can prevent or detect such activities.

### 🎯 Objectives of System Hacking

- Identify weaknesses in operating systems.
- Understand how attackers gain initial access.
- Examine privilege escalation vulnerabilities.
- Understand persistence techniques.
- Identify methods used to conceal malicious activities.
- Evaluate system logging and auditing mechanisms.
- Recommend appropriate security countermeasures.

## 1.1 Four Major Steps of System Hacking

System Hacking is generally divided into four major phases:

### 1. Gaining Access
Obtaining initial access to a target system by exploiting vulnerabilities, weak credentials, or insecure configurations.

### 2. Escalating Privileges
Increasing the level of access from a standard user account to a higher-privileged account, such as Administrator or SYSTEM in Windows.

### 3. Maintaining Access
Understanding how attackers attempt to retain access to a compromised system, even after system restarts or user logouts.

### 4. Clearing Logs
Understanding how attackers attempt to remove or manipulate evidence of their activities and how security professionals detect such behavior.

### 🔄 System Hacking Workflow

```text
          System Hacking
                |
                v
          Gaining Access
                |
                v
       Privilege Escalation
                |
                v
        Maintaining Access
                |
                v
          Clearing Logs
                |
                v
       Security Assessment
```

---

# 🔓 2. Gaining Access

## 2.1 Introduction

Gaining Access is the initial phase of system hacking in which an attacker attempts to obtain access to a target computer or network.

This may involve exploiting vulnerable services, weak authentication mechanisms, insecure network protocols, or client-side vulnerabilities.

Two techniques covered in this practical are:

1. Responder
2. Reverse Shells

---

## 2.2 Responder

### 📖 Introduction

Responder is an LLMNR, NBT-NS, and MDNS poisoner used during network security assessments.

It is commonly used to demonstrate weaknesses in Windows name-resolution protocols.

When a Windows machine cannot resolve a hostname through normal DNS resolution, it may send requests using protocols such as LLMNR or NBT-NS.

A system responding to these requests may be tricked into directing authentication attempts toward an unauthorized machine.

This can expose authentication information, including NetNTLM challenge-response material.

### 🔑 Important Concepts

| Term | Full Form | Description |
|---|---|---|
| LLMNR | Link-Local Multicast Name Resolution | Used for local network name resolution |
| NBT-NS | NetBIOS Name Service | Used for NetBIOS name resolution |
| MDNS | Multicast DNS | Used for local network name resolution |
| NTLM | NT LAN Manager | Windows authentication protocol |
| NetNTLM | NetNTLM Challenge-Response | Authentication challenge-response mechanism |

### ⚙️ How Responder Works

1. A Windows machine attempts to resolve a hostname.
2. DNS resolution fails.
3. The machine sends an LLMNR or NBT-NS request.
4. A malicious or unauthorized system responds to the request.
5. The Windows machine may attempt authentication with the responding system.
6. Authentication challenge-response material may be exposed.

### 🧪 Practical – Understanding Responder in Kali Linux

**Lab Requirements:**

| Component | Configuration |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Windows VM |
| Network | Isolated Host-only Network |
| Tool | Responder |

**Step 1: Check Network Interfaces**

Execute:

```bash
ip a
```

Identify the network interface connected to your isolated lab.

Example:

```text
eth0
```

**Step 2: Check Responder Installation**

```bash
responder --version
```

If it is not installed:

```bash
sudo apt update
sudo apt install responder -y
```

**Step 3: Understand the Responder Command**

The commonly used lab command is:

```bash
sudo responder -I eth0
```

Command explanation:

| Parameter | Description |
|---|---|
| `sudo` | Executes the command with elevated privileges |
| `responder` | Launches the Responder tool |
| `-I` | Specifies the network interface |
| `eth0` | Selected network interface |

**Security Note:** Responder can intercept authentication challenge-response material. Do not use it on public, corporate, or third-party networks. Study its behavior using a dedicated, authorized lab and synthetic test accounts. This writeup focuses on understanding and detecting the technique rather than collecting credentials.

### 🛡️ Countermeasures

- Disable LLMNR where it is not required.
- Disable NetBIOS over TCP/IP where appropriate.
- Enforce strong authentication policies.
- Use SMB signing.
- Implement network segmentation.
- Monitor suspicious name-resolution responses.
- Use secure authentication mechanisms.

---

## 2.3 Reverse Shells

### 📖 Introduction

A Reverse Shell is a technique in which a target system initiates a connection back to another machine, allowing a remote operator to interact with the target's command-line interface.

Unlike a traditional bind shell, where the target listens for incoming connections, a reverse shell establishes an outbound connection from the target.

### 🔍 Reverse Shell vs Bind Shell

| Feature | Reverse Shell | Bind Shell |
|---|---|---|
| Connection Initiation | Target connects to attacker | Attacker connects to target |
| Listening Side | Attacker machine | Target machine |
| Firewall Considerations | May use allowed outbound connections | Requires reachable inbound connection |
| Usage | Remote command-line access | Remote command-line access |

### 🔄 How a Reverse Shell Works

```text
       Attacker Machine
              |
              | Listening Service
              |
              v
        Target Executes
        a Shell Component
              |
              v
       Outbound Connection
              |
              v
       Attacker Receives
       Remote Interaction
```

### 🧪 Practical – Understanding Network Connectivity

Before studying reverse-shell behavior, verify connectivity between your authorized lab machines.

**On Kali Linux:**

```bash
ip a
```

**On Windows:**

```cmd
ipconfig
```

Check whether both machines are connected to the intended lab network.

You can verify TCP connectivity to an authorized test service with:

```bash
nc -vz 192.168.99.128 80
```

Explanation:

- `nc`: Netcat utility.
- `-v`: Verbose output.
- `-z`: Checks whether a port is reachable without sending application data.
- `192.168.99.128`: Lab target.
- `80`: HTTP port.

A successful connection indicates that the specified TCP port is reachable.

**Important:** A TCP connectivity test is not a reverse shell. Actual shell access requires a separate execution mechanism and appropriate authorization. For this writeup, reverse-shell payload deployment is intentionally excluded.

### 🛡️ Countermeasures

- Restrict unnecessary outbound connections.
- Use host-based firewalls.
- Monitor unusual network connections.
- Implement endpoint detection and response (EDR).
- Monitor suspicious child processes.
- Restrict unnecessary command interpreters.
- Apply least-privilege principles.

---

# 🔐 3. Privilege Escalation

## 3.1 Introduction

Privilege Escalation is the process of obtaining a higher level of access within a computer system.

An attacker who initially gains access through a standard user account may attempt to obtain Administrator, root, or SYSTEM privileges.

Privilege escalation generally occurs in two forms:

### 1. Vertical Privilege Escalation

Moving from a lower-privileged account to a higher-privileged account.

Example:

```text
Standard User
      |
      v
Administrator
      |
      v
SYSTEM
```

### 2. Horizontal Privilege Escalation

Accessing another user's resources or account at the same privilege level.

Example:

```text
User A  ------>  User B
```

Both accounts may have similar permissions, but one user accesses resources belonging to another.

## 3.2 Common Privilege Escalation Techniques

- Exploiting unpatched operating system vulnerabilities.
- Exploiting insecure service permissions.
- Abusing weak file and directory permissions.
- Exploiting misconfigured scheduled tasks.
- Exploiting insecure application configurations.
- Abusing Windows UAC weaknesses.
- Exploiting client-side vulnerabilities.
- Abusing exposed credentials.

---

## 3.3 Privilege Escalation Tools

Several tools are commonly used during Windows privilege escalation assessments.

| Tool | Purpose |
|---|---|
| PowerUp.ps1 | Identifies Windows privilege escalation misconfigurations |
| PowerView.ps1 | Active Directory enumeration and reconnaissance |
| BeRoot | Checks for potential local privilege escalation weaknesses |
| Seatbelt | Performs Windows security configuration and system enumeration |
| UACBypass | Refers to techniques and tools for bypassing User Account Control |
| WinPEAS | Enumerates Windows privilege escalation opportunities |

### A. PowerUp.ps1

**Introduction:**

PowerUp is a PowerShell-based tool included in the PowerSploit framework.

It helps identify common Windows privilege escalation misconfigurations.

It can examine:

- Unquoted service paths.
- Weak service permissions.
- Modifiable service binaries.
- Unattended installation files.
- Potentially exposed credentials.
- Other insecure system configurations.

**Purpose:** To identify misconfigurations that could allow a standard user to obtain elevated privileges.

**Practical Approach:**

1. Use an isolated Windows test VM.
2. Create a standard user account.
3. Perform a security configuration assessment.
4. Review identified misconfigurations.
5. Verify whether the reported permissions actually create a security risk.
6. Document the findings and remediation.

### B. PowerView.ps1

**Introduction:**

PowerView is a PowerShell tool used for Active Directory enumeration and domain reconnaissance.

It helps security professionals understand the structure and security configuration of an Active Directory environment.

It can identify:

- Domain information.
- Domain users.
- Domain groups.
- Computer accounts.
- Group memberships.
- Domain trust relationships.
- Permissions and access relationships.

**Important:** PowerView is primarily an Active Directory reconnaissance tool, not a dedicated local privilege escalation tool like PowerUp.

### C. BeRoot

**Introduction:**

BeRoot is a privilege escalation enumeration tool designed to identify potential privilege escalation weaknesses on Windows and Linux systems.

It examines system configurations and permissions that could create opportunities for privilege escalation.

Examples of areas examined:

- Service configurations.
- File permissions.
- Installed software.
- Potentially insecure configurations.

**Purpose:** Identifying possible privilege escalation paths for further manual validation.

### D. Seatbelt

**Introduction:**

Seatbelt is a Windows security assessment and enumeration tool.

It gathers information about the configuration and security posture of a Windows system.

It can examine:

- Installed software.
- Running processes.
- Local users and groups.
- Services.
- Scheduled tasks.
- Security settings.
- Application configurations.
- Potentially sensitive system information.

**Purpose:** System enumeration and identification of potential security weaknesses.

### E. UAC Bypass

**Introduction:**

User Account Control (UAC) is a Windows security feature designed to prevent unauthorized administrative changes.

It prompts users or applications for approval when elevated privileges are required.

UAC bypass refers to techniques that attempt to circumvent these elevation controls.

**Why is it important?**

If an attacker already has an appropriate user context, a UAC weakness or misconfiguration may allow elevated operations without the expected security prompt.

**Security Assessment:** Evaluate UAC configuration, monitor suspicious elevated processes, and ensure Windows security updates are installed.

---

## 3.4 Exploiting Client-Side Vulnerabilities

### 📖 Introduction

Client-side vulnerabilities are security weaknesses in applications or software running on a user's computer.

Attackers may exploit these weaknesses through malicious documents, browser-based attacks, vulnerable applications, or other user-interaction-based techniques.

Examples include:

- Outdated browser components.
- Vulnerable document readers.
- Insecure third-party applications.
- Unpatched operating system components.
- Insecure application permissions.

### Common Examples

| Vulnerability | Description |
|---|---|
| Browser Vulnerabilities | Weaknesses in web browsers |
| Application Vulnerabilities | Security flaws in installed software |
| DLL Hijacking | Abuse of insecure DLL loading behavior |
| Insecure File Permissions | Unauthorized modification of application files |
| Unpatched Software | Exploitation of known security weaknesses |

### 🛡️ Countermeasures

- Keep applications updated.
- Remove unnecessary software.
- Use application allowlisting.
- Restrict user permissions.
- Enable endpoint protection.
- Monitor suspicious application behavior.

---

## 3.5 Sticky Keys Exploitation

### 📖 Introduction

Sticky Keys is an accessibility feature in Windows designed to help users press keyboard shortcuts without holding multiple keys simultaneously.

Attackers have historically abused weaknesses involving accessibility executables to obtain unauthorized command execution in certain Windows environments.

This is commonly discussed as the Sticky Keys backdoor technique.

### Concept

```text
        Windows Login Screen
                |
                v
        Accessibility Feature
                |
                v
        Security Weakness
                |
                v
       Unauthorized Execution
```

**Security Note:** This is a historical attack technique, not a recommended modern privilege escalation method. Its exploitation steps are omitted.

### Detection and Prevention

- Protect system accessibility executables.
- Monitor unexpected changes to accessibility binaries.
- Enable Secure Boot.
- Keep Windows patched.
- Monitor unusual processes launched from the login screen.

---

# 🔄 4. Maintaining Access

## 4.1 Introduction

Maintaining Access refers to techniques used by attackers to retain access to a compromised system over an extended period.

An attacker may attempt to preserve access even after:

- System restarts.
- User logouts.
- Application restarts.
- Temporary network disconnections.

This phase is also associated with persistence techniques.

### Common Persistence Techniques

1. NTFS Alternate Data Streams.
2. Steganography.
3. Logon Autostart Execution.
4. Windows Registry Run Keys.
5. Scheduled Tasks.
6. Startup Folder Mechanisms.

---

## 4.2 NTFS Alternate Data Streams (ADS)

### 📖 Introduction

NTFS Alternate Data Streams are a feature of the NTFS file system that allows additional data streams to be associated with a file.

The primary data stream stores the normal file content, while alternate data streams can store additional information.

For example, a file may contain:

- Main content.
- Additional metadata.
- An alternate data stream.

Attackers may abuse ADS to conceal data, making it important for security professionals to understand and inspect this feature.

### 🧪 Practical – Understanding NTFS Alternate Data Streams

**Requirements:**

- Windows 10/11 VM.
- NTFS-formatted drive.
- Command Prompt.

**Step 1: Create a Test Directory**

```cmd
mkdir C:\ADS-Lab
```

**Step 2: Create a Test File**

```cmd
echo This is a normal test file > C:\ADS-Lab\test.txt
```

**Step 3: Create a Benign Alternate Data Stream**

```cmd
echo This is a harmless ADS demonstration > C:\ADS-Lab\test.txt:labdata
```

**Step 4: Read the Alternate Data Stream**

```cmd
more < C:\ADS-Lab\test.txt:labdata
```

**Step 5: Examine the File Streams**

```powershell
Get-Item C:\ADS-Lab\test.txt -Stream *
```

This command displays the available streams associated with the file.

**Step 6: Inspect the Directory**

```cmd
dir /r C:\ADS-Lab
```

The `/r` option displays alternate data streams.

### 🔍 Important Observation

The additional stream is not normally displayed as a separate file through a standard directory listing.

This is why security professionals should understand how to inspect NTFS streams.

**Note:** This practical uses harmless text data to demonstrate the file system feature.

---

## 4.3 Steganography

### 📖 Introduction

Steganography is the technique of hiding information inside another file or media object so that the existence of the hidden information is not immediately obvious.

Unlike cryptography, which protects the content of information, steganography attempts to conceal the existence of the information itself.

### Common Types

| Type | Description |
|---|---|
| Image Steganography | Hides information inside images |
| Audio Steganography | Hides information inside audio files |
| Video Steganography | Hides information inside video files |
| Text Steganography | Conceals information within text |

### Common Tools

- Steghide
- OpenStego
- ExifTool
- Binwalk

### 🧪 Practical – Inspecting Files for Hidden Information

**Step 1: Install ExifTool**

```bash
sudo apt update
sudo apt install libimage-exiftool-perl -y
```

**Step 2: Examine Image Metadata**

```bash
exiftool image.jpg
```

This displays metadata associated with the image.

**Step 3: Examine File Structure**

```bash
file image.jpg
```

**Step 4: Inspect Embedded File Signatures**

```bash
binwalk image.jpg
```

Binwalk can help identify embedded file signatures and unusual data structures.

### 🔍 Important Observation

Metadata analysis and file-signature inspection can help identify suspicious files, but they do not prove that steganography is present.

Further analysis may be required.

---

## 4.4 Logon Autostart Execution

### 📖 Introduction

Logon Autostart Execution refers to mechanisms that automatically execute programs when a user logs into a computer.

Windows provides multiple legitimate startup mechanisms.

These include:

- Startup folders.
- Registry Run keys.
- Registry RunOnce keys.
- Scheduled Tasks.
- Windows services.

Attackers may abuse these mechanisms to maintain persistence.

### 🧪 Practical – Inspecting Startup Applications

**Step 1: Open Task Manager**

Press:

```text
Ctrl + Shift + Esc
```

Navigate to:

```text
Startup Apps
```

Review the applications configured to launch during user logon.

**Step 2: Inspect Startup Folder**

Press:

```text
Win + R
```

Enter:

```text
shell:startup
```

This opens the current user's Startup folder.

To inspect the common Startup folder:

```text
shell:common startup
```

**Step 3: Inspect Startup Entries Using PowerShell**

```powershell
Get-CimInstance Win32_StartupCommand |
Select-Object Name, Command, Location, User
```

This lists configured startup commands and their locations.

### 🔍 Important Observation

Unexpected executables, unfamiliar paths, or suspicious startup entries should be investigated.

---

## 4.5 Windows Registry Run Keys

### 📖 Introduction

The Windows Registry is a hierarchical database that stores configuration information for Windows and installed applications.

Certain Registry keys allow programs to execute automatically when a user logs in.

Common locations include:

**Current User Run Key:**

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
```

**Local Machine Run Key:**

```text
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run
```

**RunOnce Key:**

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\RunOnce
```

Attackers may abuse these locations to establish persistence.

### 🧪 Practical – Inspecting Registry Run Keys

Open Command Prompt.

**Step 1: Examine Current User Run Key**

```cmd
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run"
```

**Step 2: Examine Local Machine Run Key**

```cmd
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"
```

**Step 3: Examine RunOnce Entries**

```cmd
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce"
```

### 🔍 Important Observation

Review the executable paths and associated commands.

Suspicious entries may include:

- Unknown executables.
- Programs running from temporary directories.
- Unexpected scripts.
- Unrecognized startup commands.

**Note:** These commands only inspect the Registry. They do not modify startup configurations.

### 🛡️ Countermeasures for Persistence

- Regularly inspect startup applications.
- Monitor Registry changes.
- Restrict unnecessary administrative permissions.
- Use Microsoft Defender or EDR.
- Monitor suspicious scheduled tasks.
- Review unexpected services.
- Investigate unusual executables.

---

# 🧹 5. Clearing Logs

## 5.1 Introduction

Clearing Logs refers to attempts to remove or manipulate system records to conceal unauthorized activities.

Operating systems maintain logs containing information about:

- User logins and logouts.
- Authentication failures.
- Application execution.
- System changes.
- Security events.
- Administrative activities.

Attackers may attempt to delete or modify these records after compromising a system.

This activity is commonly associated with defense evasion.

### 🎯 Objectives of Log Management

- Understand system auditing.
- Identify important security events.
- Monitor suspicious activities.
- Detect unauthorized log manipulation.
- Maintain forensic evidence.

---

## 5.2 Windows Audit Policies – auditpol

### 📖 Introduction

`auditpol` is a Windows command-line utility used to view and manage the system audit policy.

Audit policies determine which security-related activities Windows records in its Security event log.

Examples include:

- Account Logon.
- Account Management.
- Logon/Logoff.
- Object Access.
- Policy Change.
- Privilege Use.
- System Events.

### 🧪 Practical – Viewing Windows Audit Policies

Open Command Prompt as Administrator.

**Step 1: Display Audit Policy**

```cmd
auditpol /get /category:*
```

This displays the configured audit policy categories and their current settings.

**Step 2: Examine Logon Auditing**

```cmd
auditpol /get /subcategory:"Logon"
```

This displays the audit configuration for logon-related events.

**Step 3: Examine Account Management**

```cmd
auditpol /get /subcategory:"User Account Management"
```

This displays the audit settings for user account management activities.

### 🔍 Important Observation

Audit policies help determine which activities are recorded in Windows security logs.

Changing or disabling audit policies can reduce visibility into security-related activities, so changes should be authorized, documented, and monitored.

---

## 5.3 Windows Event Viewer

### 📖 Introduction

Event Viewer is a Windows utility used to view and analyze system-generated event logs.

It provides information about system operations, application errors, security events, and other activities.

### Important Windows Event Logs

| Log | Description |
|---|---|
| Application | Records application-related events |
| Security | Records security and authentication events |
| System | Records Windows system events |
| Setup | Records installation and setup events |
| Forwarded Events | Stores forwarded events from other computers |

### 🧪 Practical – Viewing Windows Event Logs

**Step 1: Open Event Viewer**

Press:

```text
Win + R
```

Enter:

```text
eventvwr.msc
```

**Step 2: Navigate to Windows Logs**

Expand:

```text
Event Viewer
    |
    +-- Windows Logs
           |
           +-- Application
           +-- Security
           +-- Setup
           +-- System
```

**Step 3: Examine Security Logs**

Navigate to:

```text
Windows Logs → Security
```

Review authentication and account-related events.

### Important Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logged off |
| 4648 | Logon attempted using explicit credentials |
| 4672 | Special privileges assigned to a new logon |
| 4720 | User account created |
| 4726 | User account deleted |
| 4732 | Member added to a security-enabled local group |
| 1102 | Security audit log cleared |

**Important:** Event ID 1102 is particularly useful when investigating the clearing of the Windows Security audit log.

### 5.4 Viewing Logs Using wevtutil

`wevtutil` is a Windows command-line utility used to manage and query Windows Event Logs.

**Step 1: List Available Logs**

```cmd
wevtutil el
```

**Step 2: Query Recent Security Events**

```cmd
wevtutil qe Security /c:10 /rd:true /f:text
```

Explanation:

| Parameter | Description |
|---|---|
| `qe` | Queries an event log |
| `Security` | Specifies the Security log |
| `/c:10` | Displays 10 events |
| `/rd:true` | Reads events in reverse chronological order |
| `/f:text` | Displays output in text format |

**Step 3: Query a Specific Event ID**

```cmd
wevtutil qe Security /q:"*[System[(EventID=4624)]]" /f:text /c:10
```

This retrieves up to 10 successful logon events.

**Security Note:** The `wevtutil` utility also supports log management operations, including clearing logs. Those destructive operations are intentionally not included here. In a security assessment, focus on detecting log tampering and preserving forensic evidence.

---

## 5.5 Clear Event Viewer Logs – clear_event_viewer_logs.bat

### 📖 Introduction

Batch files can automate Windows administrative tasks.

A file named `clear_event_viewer_logs.bat` may be designed to remove Windows Event Viewer records.

Such scripts are relevant to studying anti-forensics and defense evasion.

However, deleting event logs destroys potentially important forensic evidence.

### Security Assessment

Instead of executing a log-deletion script, examine the following:

- Whether the script attempts to modify Windows Event Logs.
- Which event logs it references.
- Whether it invokes administrative utilities.
- Whether it attempts to modify audit policies.
- Whether suspicious log-clearing activity is recorded.

**Detection:** Monitor Security Event ID 1102 and other relevant log-management activity.

---

## 5.6 Cipher Utility

### 📖 Introduction

`cipher.exe` is a Windows command-line utility associated with Encrypting File System (EFS) and NTFS encryption management.

It also includes functionality for overwriting unused disk space.

**Important:** Cipher is not primarily a Windows Event Log clearing utility.

Its `/w` option overwrites deleted data on unused disk space. It does not directly clear Event Viewer logs.

This distinction is important for CEH examinations.

---

## 5.7 Linux History and Log Security

### 📖 Introduction

Linux systems maintain command history and system logs.

These records can help administrators investigate user activities and system events.

### Important Linux History Files

| File | Description |
|---|---|
| `~/.bash_history` | Stores Bash command history |
| `~/.zsh_history` | Stores Zsh command history |
| `/var/log/auth.log` | Authentication-related logs on Debian-based systems |
| `/var/log/syslog` | General system messages |
| `/var/log/kern.log` | Kernel-related messages |

### 🧪 Practical – Viewing Linux History

**Step 1: Display Command History**

```bash
history
```

This displays previously executed commands in the current shell's history.

**Step 2: Examine Bash History File**

```bash
cat ~/.bash_history
```

This displays the saved Bash command history, if present.

**Step 3: Examine Authentication Logs**

```bash
sudo tail -n 50 /var/log/auth.log
```

This displays the latest 50 lines of the authentication log on Debian-based systems.

**Step 4: Search for Failed Authentication Attempts**

```bash
sudo grep -i "failed" /var/log/auth.log
```

This searches the authentication log for entries containing the word `failed`.

**Step 5: Examine System Logs**

```bash
sudo tail -n 50 /var/log/syslog
```

This displays recent system messages on Debian-based systems.

### 🔍 Understanding Shred

`shred` is a Linux utility designed to overwrite file contents.

It is commonly associated with secure file deletion and anti-forensics discussions.

It is not a command-history management utility.

For forensic analysis, preserve original history and log files rather than attempting to erase them.

### 🛡️ Countermeasures

- Enable appropriate audit policies.
- Forward important logs to a remote logging server.
- Use centralized log management.
- Restrict administrative permissions.
- Monitor suspicious log-management activity.
- Implement file integrity monitoring.
- Use SIEM tools such as Splunk, Microsoft Sentinel, or Wazuh.
- Maintain secure backups of important logs.

---

# 📊 6. Important System Hacking Tools Summary

| Tool | Operating System | Purpose |
|---|---|---|
| Responder | Kali Linux | LLMNR/NBT-NS/MDNS poisoning assessment |
| Netcat | Linux / Windows | Network connectivity and data transfer testing |
| PowerUp | Windows | Privilege escalation enumeration |
| PowerView | Windows | Active Directory enumeration |
| BeRoot | Windows / Linux | Privilege escalation checks |
| Seatbelt | Windows | System security enumeration |
| UACBypass | Windows | UAC bypass research |
| PowerShell | Windows | System administration and security assessment |
| ExifTool | Linux / Windows | Metadata inspection |
| Binwalk | Linux | File structure and embedded data analysis |
| auditpol | Windows | Audit policy management |
| Event Viewer | Windows | Event log analysis |
| wevtutil | Windows | Windows Event Log querying and management |
| cipher | Windows | EFS and unused disk-space management |
| shred | Linux | File data overwriting |

---

# 🎯 7. Important CEH v13 Exam Notes

1. System Hacking involves gaining access, privilege escalation, maintaining access, and clearing logs.
2. Responder is used for LLMNR, NBT-NS, and MDNS poisoning.
3. LLMNR stands for Link-Local Multicast Name Resolution.
4. NBT-NS stands for NetBIOS Name Service.
5. A reverse shell is initiated from the target system toward the remote operator.
6. Privilege escalation means obtaining higher-level permissions.
7. Vertical privilege escalation means moving to a higher privilege level.
8. Horizontal privilege escalation means accessing another user's resources at the same privilege level.
9. PowerUp is used to identify Windows privilege escalation misconfigurations.
10. PowerView is used for Active Directory enumeration.
11. BeRoot identifies potential privilege escalation weaknesses.
12. Seatbelt performs Windows security enumeration.
13. UAC stands for User Account Control.
14. Sticky Keys is an accessibility feature in Windows.
15. NTFS Alternate Data Streams allow additional data streams to be associated with files.
16. Steganography hides information inside another medium.
17. Registry Run keys are commonly associated with Windows logon autostart execution.
18. `auditpol` is used to view and manage Windows audit policies.
19. Event Viewer is used to examine Windows event logs.
20. Event ID 1102 indicates that the Windows Security audit log was cleared.
21. `wevtutil` is used to query and manage Windows Event Logs.
22. `cipher /w` overwrites unused disk space.
23. `shred` is a Linux file-overwriting utility.

---

# 🔐 8. System Hacking – Security Best Practices

- Always use isolated lab environments for exploitation testing.
- Obtain authorization before conducting security assessments.
- Use strong passwords and MFA.
- Keep operating systems and applications updated.
- Apply the principle of least privilege.
- Disable unnecessary network protocols.
- Monitor startup applications and Registry modifications.
- Enable Windows auditing.
- Forward logs to a centralized logging solution.
- Regularly inspect system configurations.
- Preserve forensic evidence during incident investigations.

---

# 📚 9. References & Documentation

**Responder**
- https://github.com/lgandx/Responder

**PowerSploit / PowerUp**
- https://github.com/PowerShellMafia/PowerSploit

**PowerView**
- https://github.com/PowerShellMafia/PowerSploit/tree/master/Recon

**Seatbelt**
- https://github.com/GhostPack/Seatbelt

**BeRoot**
- https://github.com/AlessandroZ/BeRoot

**WinPEAS**
- https://github.com/peass-ng/PEASS-ng

**Microsoft Documentation**
- https://learn.microsoft.com/en-us/windows/security/
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil
- https://learn.microsoft.com/en-us/windows/win32/fileio/alternate-data-streams

---

# ✅ 10. Conclusion

System Hacking is an important phase of ethical hacking that focuses on understanding how attackers may compromise computer systems and abuse their privileges.

This practical covered four major phases:

1. **Gaining Access:** Understanding Responder and reverse-shell concepts.
2. **Privilege Escalation:** Understanding PowerUp, PowerView, BeRoot, Seatbelt, UAC, and client-side vulnerabilities.
3. **Maintaining Access:** Understanding NTFS Alternate Data Streams, steganography, logon autostart mechanisms, and Registry Run keys.
4. **Clearing Logs:** Understanding Windows auditing, Event Viewer, auditpol, wevtutil, and Linux system logs.

By understanding these techniques and their associated countermeasures, ethical hackers can identify security weaknesses, improve system defenses, and perform effective security assessments.

**Knowledge Gained:** System Hacking fundamentals, initial access concepts, privilege escalation enumeration, persistence mechanisms, Windows Registry analysis, NTFS streams, system auditing, and log analysis.

---

⭐ **CEH v13 – Practical Writeups**

*Learn • Practice • Analyze • Document • Secure*
