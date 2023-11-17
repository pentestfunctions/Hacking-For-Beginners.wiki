<h1 align="center" style="font-size: 200px;">
  <img src="https://i.imgur.com/QLIhxDR.png" width="50">
  Penetration Testing Methodology Guide
  <img src="https://i.imgur.com/QLIhxDR.png" width="50">
</h1>
<div align="center">
  <img src="https://img.shields.io/github/stars/pentestfunctions/Hacking-For-Beginners?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/forks/pentestfunctions/Hacking-For-Beginners?style=social" alt="GitHub forks">
  <img src="https://img.shields.io/github/issues/pentestfunctions/Hacking-For-Beginners" alt="GitHub issues">
  <img src="https://img.shields.io/twitter/follow/pentestfunctions?style=social" alt="Twitter Follow">
</div>

<div align="center">
<img src="https://i.imgur.com/gt1vWeQ.png" height="250">
</div>
<h6 align="center">
<a href="https://twitter.com/intent/tweet?text=Check out the Hacking-For-Beginners repository for pentesting resources and cheatsheets: https://github.com/pentestfunctions/Hacking-For-Beginners" target="_blank">
  <img src="https://github.com/HotCakeX/Harden-Windows-Security/raw/main/images/SVGs/Twitter with URL.svg" alt="Twitter Share button">
</a>
<h6>


<details>
  <summary>Penetration Testing Tools</summary>

  | Tool        | Description                                                      | Official Website                                      |
  |:------------|:-----------------------------------------------------------------|:------------------------------------------------------|
  | Metasploit  | Penetration testing and exploitation framework                    | [Metasploit Official Website](https://www.metasploit.com/) |
  | Wireshark   | Network protocol analyzer and packet capture tool                | [Wireshark Official Website](https://www.wireshark.org/) |
  | Nmap        | Network discovery and security auditing tool                      | [Nmap Official Website](https://nmap.org/)           |
  | Burp Suite  | Web vulnerability scanner and proxy tool                         | [Burp Suite Official Website](https://portswigger.net/burp) |
  | OWASP Zap   | Open-source web application security scanner                      | [OWASP Zap Official Website](https://www.zaproxy.org/) |
  | Snort       | Network intrusion detection and prevention system                | [Snort Official Website](https://www.snort.org/)     |
  | GPG         | GNU Privacy Guard for encryption and digital signatures          | [GPG Official Website](https://gnupg.org/)           |

</details>

<details>
  <summary>Security-Focused Distributions</summary>

  | Distribution | Description                                                      | Official Website                                      |
  |:-------------|:-----------------------------------------------------------------|:------------------------------------------------------|
  | Tails        | Live operating system for privacy and anonymity                  | [Tails Official Website](https://tails.boum.org/)     |
  | Kali Linux   | Penetration testing and ethical hacking Linux distribution       | [Kali Linux Official Website](https://www.kali.org/)  |
  | Parrot OS    | Security, development, and privacy-focused operating system      | [Parrot OS Official Website](https://www.parrotsec.org/) |

</details>

<details>
  <summary>Ruby Packages for Penetration Testing</summary>

  | Package  | Description                                                      | Official Website                                      |
  |:---------|:-----------------------------------------------------------------|:------------------------------------------------------|
  | WPScan   | WordPress security scanner                                        | [WPScan Official Website](https://wpscan.com/)        |
  | Metasploit | Extensive penetration testing framework developed in Ruby        | [Metasploit Official Website](https://www.metasploit.com/) |
  | Ronin    | Ruby platform for vulnerability research and exploit development | [Ronin Official Website](http://ronin-ruby.github.io/) |
  | Snorby   | Web-based network security monitoring tool                       | [Snorby Official Website](https://snorby.org/)        |
  | BetterCap | Network attack and monitoring tool                              | [BetterCap Official Website](https://www.bettercap.org/) |

</details>

<details>
  <summary>Python Packages for Penetration Testing</summary>

  | Package    | Description                                                      | Official Website                                         |
  |:-----------|:-----------------------------------------------------------------|:---------------------------------------------------------|
  | Scapy      | Powerful interactive packet manipulation program                | [Scapy Official Website](https://scapy.net/)             |
  | SQLMap     | Automatic SQL injection and database takeover tool              | [SQLMap Official Website](http://sqlmap.org/)            |
  | Pyrit      | Allows to create massive databases to pre-compute WPA/WPA2 passphrases | [Pyrit GitHub Repository](https://github.com/JPaulMora/Pyrit) |
  | TheHarvester | Gather emails, subdomains, hosts, employee names, open ports and banners from different public sources | [TheHarvester GitHub Repository](https://github.com/laramies/theHarvester) |
  | Impacket   | Collection of Python classes for working with network protocols | [Impacket GitHub Repository](https://github.com/SecureAuthCorp/impacket) |

</details>


## <img src="https://i.imgur.com/3w50V7U.png" width="50">  **Identifying Subdomains** <img src="https://i.imgur.com/3w50V7U.png" width="50">
   - Techniques: DNS enumeration, Search engine discovery, Certificate transparency logs.
   - Tools: Sublist3r, Amass, Google Dorks, crt.sh.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/UOAurjD.png" width="50">**Identifying Virtual Hosts** <img src="https://i.imgur.com/UOAurjD.png" width="50"> 
   - Methods: Reverse IP lookup, Server banner grabbing.
   - Tools: Nmap with virtual host scanning scripts, Netcraft.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/409yiVH.png" width="50">**Identifying Alternative Websites on Ports**<img src="https://i.imgur.com/409yiVH.png" width="50">
   - Scanning: Enumerate services and open ports using tools like Nmap.
   - Identification: Banner grabbing, Service fingerprinting for web services on unconventional ports.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  4. **Source Code Reconnaissance**<img src="https://i.imgur.com/QLIhxDR.png" width="50">
   - Utilizing Code Search Tools: Grep.app, GitHub, GitLab.
   - Techniques: Pattern search for sensitive data, Endpoint discovery, Dependency checking.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  5. **Website OSINT (Open Source Intelligence)**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - Techniques: Domain registration data, Archived web pages, Related domains/IPs.
   - Tools: WHOIS lookup, Wayback Machine, Shodan, Spyse.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  6. **Identifying the Web Application Firewall (WAF)**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - Detection: HTTP response analysis, Error code analysis.
   - Evasion: IP rotation, Custom encryption of payloads, Using known bypass techniques.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  7. **Identifying and Analyzing Content Management Systems (CMS)**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - Detection: CMS fingerprinting tools like Wappalyzer, BuiltWith.
   - Exploitation: Searching for known vulnerabilities based on CMS version, Plugin/theme enumeration.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  8. **Employee OSINT**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - Gathering: LinkedIn, Company websites, Social media platforms.
   - Techniques: Identifying potential phishing targets, Gleaning organization structure.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  9. **Credential Testing and Account Security**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - **Account Cracking and Weak Password Testing**
     - Tools: Hydra, John the Ripper, Hashcat.
     - Methodologies: Brute-force attacks, Dictionary attacks, Rainbow table attacks.
   - **OSINT on Employee Credentials**
     - Techniques: Searching data breaches for leaked credentials, Social engineering for password guessing.
   - **Password Policy Analysis**
     - Evaluating the target's password policies for weaknesses.
   - **Two-Factor Authentication (2FA) Bypass Techniques**
     - Exploring methods to bypass or exploit weak 2FA implementations.
   - **Account Takeover Techniques**
     - **Registration Process Abuse**: Testing for vulnerabilities in account creation, such as email verification bypass, user enumeration.
     - **Password Reset Flaws**: Exploring weaknesses in password reset processes like insecure token generation, token interception, logic flaws.
     - **Account Recovery Exploits**: Identifying and exploiting weaknesses in account recovery questions and secondary authentication methods.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  10. **Directory Scanning and Exposure**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - Techniques: Brute force directory and file name guessing.
   - Tools: DirBuster, Dirsearch, GoBuster.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  11. **Parameter Testing and Vulnerability Scanning**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - Enumeration: Discovering parameters through browser developer tools, automated crawlers.
   - Testing:
      - **XSS Reflected**: Testing for unsanitized input reflected back in output.
      - **XSS Stored**: Identifying persistent XSS vulnerabilities in databases, message boards.
      - **XSS DOM-based**: Testing for vulnerabilities where the DOM is manipulated to execute JavaScript.
      - **Browser in Browser (BiB) Attacks**: Exploiting iframe vulnerabilities to mimic legitimate login prompts.
   - Exploitation: Crafting and deploying payloads, understanding context and encoding.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  12. **Non-Parameter Exploit Testing**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - **Social Engineering Techniques**:
      - Phishing, Pretexting, Baiting.
   - **Typo Squatting**.
   - **Other Exploits**:
      - Logic flaws, CSRF.
   - **Subdomain Takeover**: Techniques for identifying vulnerable subdomains.
   - **Clickjacking**: Testing for clickjacking vulnerabilities.
   - **SSRF (Server-Side Request Forgery)**: Identifying and exploiting SSRF vulnerabilities.
   - **XXE (XML External Entity) Injection**: Testing for XXE in applications processing XML.
   - **Deserialization Flaws**: Exploiting unsafe deserialization.
   - **WebSockets Security Testing**: Assessing WebSockets security.
   - **CORS Misconfigurations**: Testing for CORS issues.
   - **IDOR (Insecure Direct Object References)**: Identifying and exploiting IDOR.
   - **Memory Corruption Exploits**: Exploiting memory corruption vulnerabilities.
   - **Container Security Assessment**: Testing in Docker, Kubernetes.
   - **Cloud Storage Security**: Testing AWS S3, Azure Blob Storage security.
   - **Frontend Framework Vulnerabilities**: Security in Angular, React.
   - **Mobile App Integration**: Testing web-mobile interaction vulnerabilities.
   - **Web Application Protocol Testing**: Testing MQTT, CoAP in IoT.
   - **Blockchain Integration**: Security in blockchain-integrated applications.
   - **Machine Learning Model Exploitation**: Testing ML model vulnerabilities.
   - **Side-Channel Attacks**: Identifying timing attacks, other side-channel vulnerabilities.
   - **Security Headers Analysis**: Testing for HTTP security headers.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  13. **Static Code Analysis**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - Tools: Semgrep, SonarQube, Fortify.
   - Methodologies: Regular code reviews, CI/CD integration for continuous analysis.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  14. **Advanced Exploitation Techniques**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - **Business Logic Errors**: Identifying and exploiting flaws in application processes.
   - **API Security**: Testing for insecure endpoints, improper authentication.
   - **OAuth Flaws**: Exploiting misconfigurations in OAuth implementations.
   - **Server-Side Template Injection**: Identifying and exploiting template injection flaws.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  15. **Post-Exploitation Tactics**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - **Data Exfiltration**: Techniques for extracting data stealthily.
   - **Maintaining Access**: Methods for creating backdoors, persistence.
   - **Privilege Escalation**: Escalating access to higher privileges within the application.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">

## <img src="https://i.imgur.com/QLIhxDR.png" width="50">  16. **Reporting and Documentation**<img src="https://i.imgur.com/QLIhxDR.png" width="50"> 
   - **Effective Reporting**: Clear, actionable findings.
   - **Remediation Recommendations**: Practical, prioritized security improvements.
   - **File Upload Vulnerabilities**: Assessing security of file upload features.

<img src="https://i.imgur.com/6tu60vO.gif" width= "300000" alt="horizontal super thin rainbow RGB line">
