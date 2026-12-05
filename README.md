# TryHackMe Writeups

A collection of cybersecurity lab writeups and command references for hands-on learning through TryHackMe.

> Use these materials only in authorized labs and environments. Do not apply techniques or commands against systems you do not own or have permission to test.

## Repository Contents

### CTF Writeups

| Writeup | Room | Difficulty | Main Topics |
| --- | --- | --- | --- |
| [B3dr0ck](CTFs/b3dr0ck.md) | [TryHackMe — B3dr0ck](https://tryhackme.com/room/b3dr0ck) | Not specified | Linux enumeration, TLS/client certificates, privileged file reads, encoding |
| [Relevant](CTFs/Relevant%20ctf.md) | [TryHackMe — Relevant](https://tryhackme.com/room/relevant) | Medium | Windows enumeration, SMB, web exploitation, reverse shells, privilege escalation |

### Cheat Sheets

- [Nmap Cheat Sheet](Cheatsheets/nmap%20cheat%20sheet.md) — full-port, service, UDP, and vulnerability scans
- [Gobuster Cheat Sheet](Cheatsheets/Gobuster%20cheat%20sheet.md) — HTTP directory and file enumeration
- [Hydra Cheat Sheet](Cheatsheets/Hydra%20cheet%20sheet.md) — login testing across SSH, FTP, web forms, SMB, and databases

## Typical Workflow

1. Identify open services with Nmap.
2. Enumerate web and file-sharing services with Gobuster and SMB tools.
3. Record findings and validate potential vulnerabilities.
4. Obtain and document a foothold in the authorized lab environment.
5. Perform privilege escalation and confirm the target flags.

## Learning Notes

- Commands use placeholders such as `<target-ip>`, so replace them with the IP address assigned for the lab.
- Writeups focus on understanding enumeration, exploitation, and post-exploitation concepts rather than relying only on automated tools.
- Capture relevant commands and outputs as you work so each result is reproducible.

## Contributing

Improvements are welcome. Follow these guidelines:

- Use clear headings and beginner-friendly explanations.
- Avoid publishing real credentials or unnecessary personal information.
- Link to the original TryHackMe room when documenting a writeup.
- Keep cheat sheets focused on practical commands and a short explanation of each flag or workflow.
