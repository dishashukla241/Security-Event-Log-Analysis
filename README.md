## Security Event Log Analysis

## Project Overview
This project demonstrates the analysis of system logs on Kali Linux to identify potential security risks. It simulates authentication failures, sudo activity, SSH login attempts, and user account creation/deletion, providing visibility into brute-force attempts, privilege escalation, and insider threats.

## Objectives
- Simulate authentication and privilege-related events.  
- Analyze system logs using `journalctl`.  
- Identify potential security risks and suspicious activities.  

## Key Simulations
1. **Failed sudo attempts** – Mimics brute-force or incorrect credential usage.  
2. **Successful sudo sessions** – Highlights privilege escalation monitoring.  
3. **User account creation/deletion** – Detects potential insider threats.  
4. **Failed SSH login attempts** – Simulates external attack vectors.  

## Tools & Environment
- **OS:** Kali Linux  
- **Tools:** Terminal, `journalctl`  
- **Evidence:** Screenshots and log snippets  

## Key Findings
- Multiple failed authentication attempts indicate brute-force risk.  
- Monitoring privileged activity is critical for security.  
- User account changes can indicate insider threats.  
- Continuous log monitoring is essential for early threat detection.  
