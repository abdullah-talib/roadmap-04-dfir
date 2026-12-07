# Stage 4: Digital Forensics and Incident Response (DFIR)

Part of the [Blue Team Roadmap](https://github.com/abdullah-talib/blue-team-roadmap). Previous: [SOC and SIEM](https://github.com/abdullah-talib/roadmap-03-soc-siem) · Next: [Cloud Security](https://github.com/abdullah-talib/roadmap-05-cloud-security)

**Goal:** investigate a compromised Windows machine from disk and memory evidence, build a timeline of what the attacker did, and write a report that a manager and a technical team can both act on.

**Time:** 8 to 10 weeks at about 10 hours a week.

## What to learn

- [ ] Incident response lifecycle: preparation, detection, containment, eradication, recovery, lessons learned (the classic NIST SP 800-61 Rev. 2 phases; Rev. 3 maps incident response to the NIST CSF 2.0 functions)
- [ ] Order of volatility and evidence handling: chain of custody, hashing evidence, write blockers
- [ ] Disk images and triage collection (full image vs targeted collection with KAPE)
- [ ] Windows artefacts: MFT, prefetch, Amcache, Shimcache, LNK files, jump lists, registry hives, event logs
- [ ] Evidence of execution, persistence, lateral movement and data exfiltration
- [ ] Memory forensics with Volatility 3: processes, network connections, injected code
- [ ] Timeline analysis: combining artefacts into one story
- [ ] Malware triage basics: hashes, strings, sandboxes, YARA
- [ ] Writing an incident report: executive summary, timeline, findings, recommendations

## Free resources

| Resource | Type | Why |
|---|---|---|
| [Eric Zimmerman's tools](https://ericzimmerman.github.io) | Tools | Free, industry-standard parsers for Windows artefacts |
| [SANS DFIR posters and cheat sheets](https://www.sans.org/posters/) | Reference | The "Hunt Evil" and Windows forensic analysis posters are essential |
| [Volatility 3 documentation](https://volatility3.readthedocs.io) | Docs | The standard memory forensics framework |
| [Autopsy](https://www.sleuthkit.org/autopsy/) | Tool | Free graphical forensic suite |
| [13Cubed on YouTube](https://www.youtube.com/@13Cubed) | Videos | Clear explanations of Windows forensic artefacts |
| [The DFIR Report](https://thedfirreport.com) | Case studies | Real intrusions explained step by step |
| [AboutDFIR](https://aboutdfir.com) | Resource hub | Challenges, datasets, books and community links |
| [CyberDefenders](https://cyberdefenders.org) | Challenges | Disk, memory and network forensics labs |
| [Hack The Box Sherlocks](https://www.hackthebox.com) | Challenges | DFIR-focused investigation scenarios |
| [NIST SP 800-61](https://csrc.nist.gov/pubs/sp/800/61/r3/final) | Standard | Incident response guidance used worldwide |

## Hands-on labs

1. Parse the MFT and prefetch files from your own Windows VM with Eric Zimmerman's MFTECmd and PECmd, and explain three entries.
2. Take a memory image of your lab VM while running a test program, then find that program with Volatility 3 (`windows.pslist`, `windows.netscan`).
3. Solve three forensic challenges on CyberDefenders or Hack The Box Sherlocks.
4. Read three reports on The DFIR Report and map each attack to ATT&CK techniques.

## Portfolio project

Publish **investigation write-ups** for public challenges, each one following the same structure: scenario, evidence, tools, timeline, findings, ATT&CK mapping and lessons learned. Do not publish write-ups for challenges that are still active. See [dfir-writeups](https://github.com/abdullah-talib/dfir-writeups) for the template.

## Done when

- [ ] Given a disk image, you can say which program ran, when, and from where
- [ ] You can find a malicious process in a memory image
- [ ] You have three complete write-ups on GitHub that a stranger can follow

## License

[MIT](LICENSE)
