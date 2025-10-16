# SIEM-Sigma-Rules

## Overview

This repository contains a collection of 20 SIGMA rules designed for SIEM (Security Information and Event Management) systems to detect various suspicious and malicious activities. SIGMA is a generic and open signature format that allows you to describe relevant log events in a straightforward manner. The rules in this repository are written in the YAML-based SIGMA format and can be converted to various SIEM query languages.

The primary goal of this project is to provide a practical and shareable set of detection mechanisms that can help security analysts and threat hunters identify potential security threats across different platforms.

## Table of Rules

Below is a list of the SIGMA rules included in this repository, along with a brief description of the threat they are designed to detect.

| Rule File Name | Platform | Description |
| --- | --- | --- |
| `lnx_base64_shebang_exec.yml` | Linux | Detects shell scripts that start with a base64 encoded shebang, a technique sometimes used for obfuscation. |
| `lnx_curl_wget_bash_execute.yml` | Linux | Identifies the use of `curl` or `wget` to download and immediately execute a script, a common method for malware downloaders. |
| `lnx_iptables_ufw_flush.yml` | Linux | Detects the flushing or disabling of firewall rules using `iptables` or `ufw`, which could be an attempt to weaken security. |
| `lnx_multiple_failed_login.yml` | Linux | Flags multiple consecutive failed login attempts, which may indicate a brute-force attack. |
| `lnx_nc_command_execution.yml` | Linux | Monitors for the execution of `netcat` (`nc`), a versatile networking tool that can be used for malicious purposes like reverse shells. |
| `lnx_net_conn_discovery.yml` | Linux | Detects commands used for network connection discovery, which could be part of a reconnaissance phase. |
| `lnx_python_reverse_shell.yml` | Linux | Identifies the execution of a Python-based reverse shell, a common technique for establishing a backdoor. |
| `lnx_remove_package.yml` | Linux | Monitors for the uninstallation of security-related packages, which could be an attempt to disable security controls. |
| `lnx_ssh_initiation.yml` | Linux | Detects the initiation of an SSH connection, which can be monitored for unusual or unauthorized access. |
| `lnx_sudo_command_execute.yml` | Linux | Flags the execution of commands with `sudo`, which can be used to escalate privileges. |
| `mac_user_account_creation.yml` | macOS | Detects the creation of a new user account on macOS, which could be an indicator of persistence. |
| `win_7zip_password_compression.yml` | Windows | Monitors for the use of 7-Zip to create a password-protected archive, which can be used for data exfiltration. |
| `win_large_data_transfer_strage_ip.yml` | Windows | Detects the transfer of a large amount of data from a host, which could be a sign of data exfiltration. |
| `win_memory_dump.yaml` | Windows | Identifies the creation of a memory dump, a technique often used by attackers to extract sensitive information like credentials. |
| `win_multiple_failed_login_same_src.yml` | Windows | Flags multiple failed login attempts from the same source on a Windows host, which may be indicative of a brute-force or password-spraying attack. |
| `win_nc_command_execute.yml` | Windows | Monitors for the execution of `netcat` (`nc.exe`) on Windows, which can be used to establish reverse shells or backdoors. |
| `win_powershell_remote_execution.yml` | Windows | Detects the use of PowerShell for remote command execution, a common technique for lateral movement. |
| `win_registry_key_write.yml` | Windows | Monitors for the creation or modification of specific registry keys often used by malware for persistence. |
| `win_removable_media_arrival_event.yml` | Windows | Detects the mounting of removable media, which can be a vector for malware infection or data theft. |
| `win_sysmon_powershell_iex_download_execute.yml`| Windows | Leverages Sysmon event logs to detect suspicious PowerShell download and execute commands. |

## Getting Started

### Prerequisites

To use these SIGMA rules, you will need a SIEM solution that supports the SIGMA format or has a converter to its native query language. Some popular SIEMs that support SIGMA include:
*   Splunk
*   Elasticsearch
*   Microsoft Sentinel
*   QRadar

You will also need to ensure that the necessary log sources are being collected and forwarded to your SIEM. The specific log sources required will depend on the rules you want to implement, but common sources include:
*   Linux audit logs
*   Windows Event Logs (including Sysmon)
*   Firewall logs
*   Application logs

### Usage

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/SIEM-Sigma-Rules.git
    ```
2.  **Convert the rules:**
    Use a tool like `sigmac` to convert the SIGMA rules to the query language of your SIEM. For example, to convert a rule for Splunk, you would use a command like this:
    ```bash
    sigmac -t splunk -c splunk-windows rules/windows/win_multiple_failed_login_same_src.yml
    ```
3.  **Import and configure the rules in your SIEM:**
    Once converted, you can import the queries into your SIEM and configure them as detection rules or alerts.

## Contributing

Contributions to this project are welcome! If you have a new rule to add or an improvement to an existing one, please feel free to open a pull request.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.