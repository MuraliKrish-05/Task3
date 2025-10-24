Name : G Murali Krishnan
Email : 🔗 [muralikrishnaganeshkumar@gmail.com](muralikrishnaganeshkumar@gmail.com)



🛡️ Nessus Host Discovery Vulnerability Assessment Report
This document presents a step-by-step Nessus vulnerability assessment performed on a local host using the Host Discovery scan policy. The screenshots attached at each step illustrate the procedure and corresponding results.

🧩 Step 1: Install Nessus Tool
Download Nessus from the official Tenable website:
🔗 https://www.tenable.com/downloads/nessus

Register with a valid email to receive a free activation key.

After installation, open Nessus in your browser.

Go to Settings → Software Update and manually update all plugins.

Once the updates are complete, Nessus is ready for scanning.



🖥️ Step 2: Identify Local IP Address
Before scanning, find the IP address of your target host (your own system).
Use the following command in Command Prompt:

bash
ipconfig
This displays your IPv4 address, which will be used as the scan target.

![Step 2 - IP Check](ip.png)

🚀 Step 3: Create a New Scan in Nessus
Open Nessus.

Click New Scan from the dashboard to begin creating a new scan template.

Choose Host Discovery from the available scan templates — this type of scan identifies live hosts and open ports on the network.

![Step 3 - Scan list](ns1.png)

⚙️ Step 4: Configure the Host Discovery Scan
In the scan configuration page:

Enter a descriptive name (e.g., Local Network Host Discovery).

In the Targets field, paste the IP address you found using ipconfig.

Save the scan and click Launch to start scanning.

![Step 4 - Host scan](ns2.png)

📊 Step 5: View Scan Results
After the scan completes, the results will show detected hosts and open ports.

Scan Summary:

Policy: Host Discovery

Scanner: Local Scanner

Start Time: Today at 5:32 PM

End Time: Today at 5:32 PM

Elapsed: a few seconds

Severity Base: CVSS v3.0

Open Ports Detected:

text
135, 139, 445, 49664, 49665, 49668, 49669, 49674, 49680
These ports are typically related to Windows networking and RPC services such as SMB, NetBIOS, and Remote Procedure Call endpoints.

![Step 5 - scan](ns3.png)
![Step 5 - scan](ns4.png)

🧠 Step 6: Analyze Vulnerabilities
Navigate to the Vulnerabilities tab in Nessus.
This section lists discovered issues, their severity levels, and plugin information.

Discovered Findings:

Severity	Vulnerability Name	Family	Count
Info	Nessus Scan Information	Settings	1
Info	Ping the Remote Host	Port Scanners	1
Both findings are informational, meaning they do not represent direct vulnerabilities but provide useful details for understanding scan results.



🧾 Step 7: Research and Apply Mitigations
Although this Host Discovery scan revealed only informational findings, several open ports (135, 139, 445, 496xx) indicate that the host is running SMB/NetBIOS services, which can pose security risks if exposed to external networks.

🔒 Recommended Fixes:
Restrict Network Access

Block SMB/RPC ports (135, 139, 445) on firewalls and routers unless absolutely necessary.

Allow only trusted hosts or internal segments to access these services.

Disable Unused Services

If file sharing or remote management is unnecessary, disable related Windows services.

Patch and Update Regularly

Keep Windows and related components updated to mitigate known vulnerabilities.

Disable SMBv1 (if enabled)

powershell
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -NoRestart
Enable Host-Based Firewall

Configure Windows Defender Firewall to block inbound SMB and NetBIOS connections from untrusted sources.

Use Credentialed Scans for Deeper Analysis

Perform a full credentialed Nessus scan (Basic Network Scan) for detailed vulnerability data such as outdated software, misconfigurations, and CVE reports.

🧩 Summary of Results
Parameter	Details
Scan Type	Host Discovery
Scanner Used	Nessus Local Scanner
Detected Host Count	1
Open Ports	135, 139, 445, 49664–49680
Vulnerabilities Found	2 (Informational only)
Highest Severity	Info
Risk Level	Low (Informational)
🧰 Tools Used
Nessus Professional / Essentials — For host discovery and port scanning

Windows Command Prompt — For retrieving target IP address (ipconfig)

Web Browser — Accessing Nessus Dashboard (localhost:8834)

🧱 Conclusion
The Nessus Host Discovery scan successfully identified one live host with several open Windows service ports. While the vulnerabilities reported are only informational, the open SMB and RPC ports could become entry points if exposed externally. It is recommended to apply the mitigations listed above and perform periodic scans using credentialed policies for comprehensive coverage