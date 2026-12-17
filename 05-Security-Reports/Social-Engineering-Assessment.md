\# Entreprise X — Social Engineering Security Assessment



\## 1. Project Overview



This project explores social engineering risks through controlled, harmless demonstrations in the Entreprise X cybersecurity laboratory.



The objectives were to demonstrate how deceptive messages and misleading file names can influence users, and how network monitoring and file-analysis tools can support security awareness and detection.



All scenarios used fictional content in an isolated educational environment.



\## 2. Laboratory Environment



| Component | Configuration |

|---|---|

| Testing machine | Kali Linux — 192.168.2.3 |

| Client machine | Windows 7 — 192.168.40.21 |

| Firewall | pfSense 2.7.2 |

| Network monitoring | Suricata IDS/IPS |

| HTTP service | Python HTTP Server — TCP/8080 |

| File identification | Linux `file` command |

| Integrity verification | SHA-256 |

| Antivirus analysis | ClamAV |



The existing Entreprise X network architecture was preserved.



\## 3. Demonstrated Scenarios



\### 3.1 Security Awareness Landing Page



A fictional Entreprise X awareness page was hosted on Kali Linux using Python's HTTP server.



The Windows client accessed the page at:



`http://192.168.2.3:8080`



The page displayed an educational security-awareness message. No credentials were requested or collected.



\### 3.2 Phishing Awareness Simulation



A fictional email scenario was prepared in a text file named `email-simulation.txt`.



The message used urgency and security-related language to illustrate common social engineering techniques. It referenced the educational landing page.



The file was made available through the local HTTP server and accessed from the Windows client. It was not a real phishing campaign or an email sent to external recipients.



\### 3.3 Misleading File Extensions



Three harmless files were examined:



\- `Facture\_Entreprise\_X.txt`

\- `Facture\_Entreprise\_X.pdf`

\- `Facture\_Entreprise\_X.pdf.exe.txt`



The Linux `file` command identified the two files with misleading extensions as ASCII text.



This demonstrated that a file's displayed name or extension does not necessarily represent its actual format.



\## 4. Detection and Analysis



\### 4.1 Network Traffic Observation



HTTP traffic between the Windows client and Kali server was observed.



The destination was Kali at `192.168.2.3`, TCP port `8080`.



The observed requests included HTTP GET activity from the Windows client.



\### 4.2 Suricata Custom Rule



A custom alert rule was configured on the Suricata LAN interface.



\- SID: `1000003`

\- Message: `ENTREPRISE-X SOCIAL ENGINEERING - Awareness page HTTP access`

\- Action: `alert`

\- Protocol: HTTP

\- Source: `192.168.40.21`

\- Destination: `192.168.2.3`

\- Destination port: `8080`

\- Detection condition: HTTP GET request



The rule successfully generated alerts when the Windows client accessed the awareness page and the simulated email file.



\*\*Detection limitation:\*\* This rule identifies matching HTTP GET requests to the specified server and port. It does not determine whether a message is malicious, identify the user's intention, or prove that a compromise occurred.



\### 4.3 SHA-256 File Integrity Verification



SHA-256 fingerprints were calculated for the three demonstration files.



| File | SHA-256 |

|---|---|

| Facture\_Entreprise\_X.txt | `6c6743fd109b914e11a997f9ec34bf9eff6b5cba38c428b1f965bd154b1d9bbf` |

| Facture\_Entreprise\_X.pdf | `6f096cbe7e7f18510f164a483bd4175b0d25ac4667ed9dcefd612c49e840c8f4` |

| Facture\_Entreprise\_X.pdf.exe.txt | `05074b3bde8200e9a0366e1c2a030c1669045e968249afd0bc38a57d2196c8da` |



SHA-256 can help verify whether file contents have changed. It does not determine whether a file is malicious.



\### 4.4 Antivirus Analysis



ClamAV was used to scan the demonstration files.



The scans did not report a threat detection.



A clean antivirus result does not guarantee that a file is completely safe. It means that the scanning engine did not identify a known threat in the scanned files.



\## 5. Main Findings



1\. A user can access a deceptive-looking awareness page over HTTP.

2\. Urgency and security-related language are useful examples for explaining social engineering techniques.

3\. File extensions can be misleading.

4\. Suricata can detect network requests matching a custom rule.

5\. SHA-256 supports file integrity verification.

6\. Antivirus scanning is useful but cannot guarantee absolute safety.



\## 6. Security Recommendations



\- Train employees to recognize suspicious messages and unexpected requests.

\- Verify senders and URLs before opening links.

\- Configure Windows to display complete file extensions.

\- Avoid opening unexpected attachments.

\- Keep antivirus software and signatures updated.

\- Monitor unusual network activity with IDS/IPS tools.

\- Use HTTPS for legitimate web services.

\- Apply least-privilege access controls.

\- Establish a procedure for reporting suspicious emails and files.



\## 7. Project Scope and Limitations



This project was an educational simulation.



It did not involve real credential collection, malware execution, exploitation, unauthorized access, or real phishing campaigns.



The custom Suricata rule was designed to detect a specific HTTP access pattern. It does not detect every form of social engineering.



\## 8. Conclusion



The Entreprise X Social Engineering project demonstrates the relationship between human-factor risks, network monitoring, and basic file analysis.



It highlights that technical security controls are important, but user awareness remains an essential part of an organization's cybersecurity strategy.



\*\*Project status:\*\* Demonstrations completed. Documentation and GitHub publication in progress.
