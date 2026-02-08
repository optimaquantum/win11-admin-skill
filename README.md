# win11-admin

Claude Code Skill for Windows 11 system administration and hardening.

## What it does

Production-ready PowerShell commands and procedures for managing Windows 11 Pro/Enterprise systems. Covers everything the `powershell-master` skill doesn't: OS-level administration, security hardening, and system optimization.

## Coverage

| Area | What's included |
|------|----------------|
| **Registry** | CRUD operations, common taskbar/explorer/startup tweaks, backup/restore |
| **Services** | Management, safe-to-disable list, never-disable list |
| **Group Policy** | Telemetry, Windows Update, Defender, lock screen via local registry policies |
| **Debloating** | AppX bloatware removal, telemetry/tracking disable, Copilot/Recall disable |
| **Performance** | Visual effects, power plans, memory/disk cleanup, startup optimization |
| **Hardening** | CIS/STIG baselines: passwords, audit policy, SMB, UAC, NetBIOS, LLMNR |
| **Defender** | 16 ASR rules, network protection, controlled folder access, cloud protection |
| **Firewall** | Rules management, IP blocking, backup/restore, default deny inbound |
| **Network** | DNS config, active connections, listening ports, adapter management |
| **Scheduled Tasks** | Create/disable tasks, telemetry task list |
| **Windows Update** | Pause updates, active hours, WSUS configuration |
| **Users & Permissions** | Local accounts, groups, ACLs, UAC levels |

## Safety

Every section follows these rules:
1. Create System Restore Point before changes
2. Backup registry keys before modifying
3. Provide rollback commands for every change
4. Lists of things you should NEVER disable

## Installation

Copy the `win11-admin` folder to your Claude Code skills directory:

```
~/.claude/skills/win11-admin/
```

Or place it wherever you keep your skills (e.g., `C:\skills\win11-admin\`).

## Pairs well with

- [powershell-master](https://github.com/JosiahSiegel/claude-plugin-marketplace) - PowerShell scripting, modules, CI/CD, cloud automation
- [sysadmin-agents](https://github.com/optimaquantum) - Linux server administration

## License

MIT
