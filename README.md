# Malik Daniyal Ahmed

I'm a Computer Science student at the University of Haripur, Pakistan, preparing for an entry-level SOC analyst role. I investigate authentication logs and network traffic in my home lab. My reports explain what triggered the investigation, how I checked the evidence and which questions remain open.

## SOC investigations

### [16 failed SSH logins, then a success 31 seconds later](https://github.com/daniyal021/Linux-SSH-Investigation)

The failed attempts used the server hostname as a username. The successful connections used a different account. I reconstructed the sequence from CentOS logs and confirmed the activity was part of my own lab practice. The logs alone could not identify which session deleted the test account.

[Read the case note](https://github.com/daniyal021/Linux-SSH-Investigation/blob/main/Incident-Report.md) · [Inspect the log excerpts](https://github.com/daniyal021/Linux-SSH-Investigation/blob/main/Evidence.log)

### [Tracing an executable download in Wireshark](https://github.com/daniyal021/Malware-Traffic-Analysis-Wireshark)

I followed an HTTP request for a Windows executable through a training packet capture and examined the host's subsequent outbound traffic. The server returned HTTP 200. Whether the file ran on the host remained an open question.

[Read the incident report](https://github.com/daniyal021/Malware-Traffic-Analysis-Wireshark/blob/main/Incident-Report.md) · [Follow the walkthrough](https://github.com/daniyal021/Malware-Traffic-Analysis-Wireshark/blob/main/Blog-Post.md)

## Tools and current practice

- **Splunk and SPL** · Comparing Windows logon patterns and reviewing firewall decisions
- **Linux** · Building event timelines with `grep`, `awk`, `sort` and `uniq`
- **Wireshark** · Reviewing DNS lookups, HTTP responses and TCP conversations

I'm currently practicing how to correlate Windows Security and Sysmon events in Splunk to explain what happened after a login.

## Internship and training

- [DecodeLabs Cybersecurity Internship](https://github.com/daniyal021/DecodeLabs-CyberSecurity-Internship) · Four Python projects with reports and screenshots, including phishing analysis and a system security checklist
- Aspire Leaders Program · 2026 Cohort 4, completed

[Connect with me on LinkedIn](https://www.linkedin.com/in/malik-daniyal-948407287)
