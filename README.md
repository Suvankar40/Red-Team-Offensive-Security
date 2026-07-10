# Red-Team-Offensive-Security


C2 frameworks, AD attacks, exploitation kits, post-exploitation. Authorized testing only.

Pro tip: Sliver and Havoc are the modern open-source Cobalt Strike alternatives — start there before paying.

Tool	Description	Install / Link
AD Attack & Defense	Comprehensive Active Directory attack reference	git clone https://github.com/infosecn1nja/AD-Attack-Defense.git
Arjun	HTTP parameter discovery suite	pip3 install arjun
BloodHound	AD attack-path graph analysis	git clone https://github.com/BloodHoundAD/BloodHound.git
BloodHound CE	Community Edition of BloodHound — modernized stack	docker pull specterops/bloodhound:latest
Brute Ratel C4	Premium C2 with strong AV/EDR evasion	bruteratel.com
Certipy	Active Directory Certificate Services enumeration and abuse	pip3 install certipy-ad
Cobalt Strike	Premium adversary simulation / red team framework	cobaltstrike.com
CrackMapExec	Post-exploitation tool for AD networks	pip3 install crackmapexec
CRLFuzz	Fast CRLF-injection scanner in Go	go install github.com/dwisiswant0/crlfuzz/cmd/crlfuzz@latest
Dalfox	Fast, intelligent XSS scanner	go install github.com/hahwul/dalfox/v2@latest
Evil-WinRM	Ultimate WinRM shell for hacking/pentesting	apt install evil-winrm
Ghauri	Advanced cross-platform tool to detect/exploit SQLi	git clone https://github.com/r0oth3x49/ghauri.git
Gxss	Test parameters for cross-site scripting reflection	go install github.com/KathanP19/Gxss@latest
HackTricks	Pentesting / hacking knowledge base by carlospolop	book.hacktricks.xyz
Havoc	Modern, malleable post-exploitation C2 framework	git clone https://github.com/HavocFramework/Havoc.git
Impacket	Python classes for working with network protocols (Windows attacks)	pip3 install impacket
Kerbrute	Tool for performing Kerberos pre-auth bruteforcing	go install github.com/ropnop/kerbrute@latest
kiterunner	Contextual content-discovery for modern API endpoints	go install github.com/assetnote/kiterunner/cmd/kr@latest
Merlin	Cross-platform HTTP/2 post-exploitation server and agent in Go	go install github.com/Ne0nd0g/merlin@latest
Metasploit Framework	Industry-standard exploitation framework with 2000+ modules	apt install metasploit-framework
Mythic	Cross-platform, post-exploit, multi-user red team framework	git clone https://github.com/its-a-feature/Mythic.git
NetExec (nxc)	CrackMapExec maintained successor — AD network exploitation	pip3 install git+https://github.com/Pennyw0rth/NetExec
Nighthawk	Premium evasive C2 by MDSec (Cobalt Strike alt)	mdsec.co.uk
NoSQLMap	Automated NoSQL database enumeration and exploitation	git clone https://github.com/codingo/NoSQLMap.git
Nuclei Templates	Community-curated templates for Nuclei	git clone https://github.com/projectdiscovery/nuclei-templates.git
ParamMiner (Burp ext)	Discover hidden, unlinked HTTP parameters in Burp	git clone https://github.com/PortSwigger/param-miner.git
PayloadsAllTheThings	Web app pentest payloads, bypasses, and methodology	git clone https://github.com/swisskyrepo/PayloadsAllTheThings.git
PetitPotam	PoC tool to coerce Windows hosts to authenticate to attacker	git clone https://github.com/topotam/PetitPotam.git
PowerShell Empire	Post-exploitation framework with PS-based agents	git clone https://github.com/BC-SECURITY/Empire.git
Rubeus	C# toolset for raw Kerberos interaction and abuse	git clone https://github.com/GhostPack/Rubeus.git
SharpHound	C# data collector for BloodHound	git clone https://github.com/BloodHoundAD/SharpHound.git
Sliver	Open-source adversary emulation/red-team framework (Cobalt Strike alt)	go install github.com/bishopfox/sliver/server@latest
SSRFmap	Automated SSRF detection and exploitation framework	git clone https://github.com/swisskyrepo/SSRFmap.git
Villain	High-level stage 0/1 C2 framework for handling sibling agents	git clone https://github.com/t3l3machus/Villain.git
XSStrike	Advanced XSS scanner with crawler and payload generator	git clone https://github.com/s0md3v/XSStrike.git
43. 🛡️ Blue Team & Defensive Security
SIEM, EDR, network monitoring, detection engineering, IR.

Pro tip: Wazuh is your free Splunk replacement. Pair it with Sigma rules + Suricata for a full SOC stack on commodity hardware.

Tool	Description	Install / Link
Atomic Red Team	Library of small detection-test scripts mapped to MITRE ATT&CK	git clone https://github.com/redcanaryco/atomic-red-team.git
Chainsaw	Hunt threats in Windows event logs — fast forensics	git clone https://github.com/WithSecureLabs/chainsaw.git
Cortex (TheHive)	Observable analysis and active response engine	docker pull thehiveproject/cortex:latest
Elastic Stack (ELK)	Elasticsearch + Logstash + Kibana — log analytics	docker pull docker.elastic.co/elasticsearch/elasticsearch:latest
Falco	Cloud-native runtime security	git clone https://github.com/falcosecurity/falco.git
Graylog	Open-source log management / SIEM	docker pull graylog/graylog:latest
Hayabusa	Windows event log fast forensics timeline generator	git clone https://github.com/Yamato-Security/hayabusa.git
Loki	Simple IOC and YARA scanner by Florian Roth	git clone https://github.com/Neo23x0/Loki.git
MITRE ATT&CK	Adversary tactics, techniques, and procedures knowledge base	attack.mitre.org
MITRE CALDERA	Cyber adversary emulation platform	git clone https://github.com/mitre/caldera.git
MITRE D3FEND	Defensive countermeasure knowledge graph	d3fend.mitre.org
osquery	SQL-powered OS instrumentation/monitoring/analytics	apt install osquery
RITA	Real Intelligence Threat Analytics — beaconing/long-conn detection	git clone https://github.com/activecm/rita.git
Security Onion	Linux distro for threat hunting, monitoring, and log management	securityonionsolutions.com
Sigma	Generic signature format for SIEM detections	git clone https://github.com/SigmaHQ/sigma.git
sigma-cli	Convert Sigma rules to native SIEM queries	pip3 install sigma-cli
Snort	Open-source intrusion-prevention/detection system	apt install snort
Suricata	High-perf network IDS / IPS / NSM	apt install suricata
TheHive	Scalable, free, open-source case management for SOCs	docker pull strangebee/thehive:latest
Tracee	Runtime security and forensics using eBPF (Aqua)	git clone https://github.com/aquasecurity/tracee.git
Velociraptor	Endpoint visibility and digital forensics — query-driven	git clone https://github.com/Velocidex/velociraptor.git
Velociraptor Server	Centralized server for Velociraptor agents	docs.velociraptor.app
Wazuh	Open-source XDR / SIEM platform	git clone https://github.com/wazuh/wazuh.git
Zeek (Bro)	Powerful network analysis framework for security monitoring	apt install zeek
44. 🛰️ Threat Intel Platforms
CTI platforms — open-source and enterprise.

Pro tip: MISP is free and powerful. OpenCTI gives you a STIX2-native graph DB. Both run as Docker stacks.

Tool	Description	Install / Link
Anomali ThreatStream	Enterprise threat intel aggregation platform	anomali.com
CrowdStrike Falcon Intelligence	Premium adversary intel from CrowdStrike	crowdstrike.com
Digital Shadows SearchLight	Brand protection + dark web monitoring (now ReliaQuest GreyMatter DRP)	reliaquest.com
EclecticIQ Intelligence Center	STIX/TAXII-native threat intel platform	eclecticiq.com
Flashpoint	Business risk intel from criminal forums and dark web	flashpoint.io
Intel471	Premium adversary intelligence and underground monitoring platform	intel471.com
IntSights	External threat protection and intel (now part of Rapid7)	intsights.com
KELA	Cybercrime intelligence and dark-web monitoring	kelacyber.com
Mandiant Advantage	Threat intel from Google's Mandiant team	mandiant.com
OpenCTI	Open-source CTI platform structured around STIX2	docker pull opencti/platform
SOCRadar	Extended threat intel — attack surface + dark web + brand	socradar.io
ThreatConnect	Threat intel platform combining intel and SOAR	threatconnect.com
ThreatQ	Threat intel platform for SOCs	threatq.com
Yeti	Open distributed threat intelligence platform	git clone https://github.com/yeti-platform/yeti.git
45. 🔬 Digital Forensics & Reverse Engineering
Disk/memory forensics, malware reverse engineering, timeline tools, binary analysis.

Pro tip: Volatility 3 + Plaso (log2timeline) + KAPE = the modern DFIR triage stack. Ghidra > IDA Free for static analysis.

Tool	Description	Install / Link
Binary Ninja	Modern reverse engineering platform with API	binary.ninja
Cutter	GUI for radare2/rizin reverse-engineering	git clone https://github.com/rizinorg/cutter.git
Dissect	Fox-IT framework for fast forensic image analysis	pip3 install dissect
Eric Zimmerman's Tools	Suite of free Windows DFIR utilities	ericzimmerman.github.io
FTK Imager	Forensic disk imaging tool by AccessData	exterro.com
Ghidra	NSA's open-source software reverse engineering suite	git clone https://github.com/NationalSecurityAgency/ghidra.git
IDA Free	Free version of IDA disassembler/decompiler	hex-rays.com
KAPE	Kroll Artifact Parser and Extractor — fast triage collection	kroll.com
PhotoRec	File data recovery — focuses on multimedia	apt install testdisk
Plaso (log2timeline)	Super-timeline creation from forensic artifacts	pip3 install plaso
radare2	Reverse engineering framework	apt install radare2
RegRipper	Open-source Windows registry parsing tool	git clone https://github.com/keydet89/RegRipper3.0.git
Rekall	Memory forensics tooling (legacy fork of Volatility)	pip3 install rekall
rizin	Modern fork of radare2 with cleaner API	git clone https://github.com/rizinorg/rizin.git
The Sleuth Kit	Library and CLI tools for forensic disk analysis	apt install sleuthkit
Volatility 3	Memory forensics framework	pip3 install volatility3
46. 🎓 Training, Labs & CTF
Hands-on practice — paid platforms and free local labs.

Pro tip: Free path: TryHackMe → PortSwigger Academy → HackTheBox retired boxes. Paid path: HTB Academy + OffSec PG.

Tool	Description	Install / Link
BugBountyHunter	Web hacking training and labs	bugbountyhunter.com
CTFtime	Calendar of upcoming and past CTF events	ctftime.org
Cybrary	Free + paid cybersecurity courses	cybrary.it
DVWA	Damn Vulnerable Web Application — classic appsec lab	git clone https://github.com/digininja/DVWA.git
Hack The Box	Online pentesting labs and CTFs	hackthebox.com
Hacker101	Free HackerOne course library and CTF	hacker101.com
Immersive Labs	Cyber skills platform with hands-on exercises	immersivelabs.com
Metasploitable	Intentionally vulnerable Linux VM for Metasploit practice	docs.rapid7.com
OffSec Proving Grounds	OSCP-style training labs by Offensive Security	offsec.com
OverTheWire Wargames	Free wargames for learning offensive security from scratch	overthewire.org
OWASP Juice Shop	Modern, intentionally insecure web app — covers OWASP Top 10	docker pull bkimminich/juice-shop
OWASP WebGoat	Deliberately insecure Java-based web app for training	docker pull webgoat/webgoat
PentesterLab	Hands-on web-app pentesting training	pentesterlab.com
picoCTF	Free CTF and learning platform built by CMU	picoctf.org
PortSwigger Web Security Academy	Free, world-class web security training (by Burp Suite team)	portswigger.net
pwn.college	Free college-level cybersecurity education from ASU	pwn.college
PwnedHub	Intentionally-vulnerable web app for hands-on appsec training	git clone https://github.com/practisec/pwnedhub.git
Root-Me	500+ challenges and 100+ virtual labs	root-me.org
TryHackMe	Beginner-friendly cybersecurity training platform	tryhackme.com
VulnHub	Free downloadable vulnerable VMs for offline practice	vulnhub.com
VulnYX	Online platform with vulnerable boxes (free + premium)	vulnyx.com
