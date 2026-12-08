# Wazuh SIEM & Endpoint Hardening

## Goal
Monitor my endpoints for security events and harden them against the CIS Windows benchmark.

## Setup
- Deployed a Wazuh manager in my Proxmox lab
- Enrolled a Windows laptop as an agent, reporting over a WireGuard VPN tunnel
- Using the Wazuh dashboard to review alerts and Security Configuration Assessment (SCA) results

## Alert Triage
- Investigated a level 12 "Agent event queue is flooded" alert (rule 204)
- Determined it was a one-time burst of events, not malicious activity
- Documented the fix: tuning the agent's client buffer (queue size and events per second) if it recurs

## CIS Benchmark Hardening
Used Wazuh SCA to find failed CIS checks and remediated them:
- Password policy: history (24), minimum age (1 day), minimum length (14)
- Account lockout: threshold, duration, and reset counter (15 minutes)
- Renamed the built-in Administrator and Guest accounts
- Forced advanced audit policy subcategories to override legacy settings

## Skills
SIEM, alert triage, CIS benchmarks, Windows hardening, Group/Local Security Policy, PowerShell
