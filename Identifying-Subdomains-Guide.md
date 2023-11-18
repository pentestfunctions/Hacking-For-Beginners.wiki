
# Subdomain Enumeration Guide for CTF Challenges

This guide provides a comprehensive set of commands and websites for subdomain enumeration targeting `example.com` in a CTF (Capture The Flag) context.

## Table of Contents
- [Using Search Engines](#using-search-engines)
- [Certificate Transparency Logs](#certificate-transparency-logs)
- [DNS Brute Forcing](#dns-brute-forcing)
- [Checking DNS Zone Transfers](#checking-dns-zone-transfers)
- [Third-Party Services](#third-party-services)
- [Subdomain Enumeration Tools](#subdomain-enumeration-tools)
- [Archives (Wayback Machine)](#archives-wayback-machine)
- [DNS Record Analysis](#dns-record-analysis)
- [Subdomain Takeover Tools](#subdomain-takeover-tools)
- [Additional Online Tools](#additional-online-tools)

---

## Using Search Engines
![Google](https://img.shields.io/badge/Google-D14836?style=for-the-badge&logo=google&logoColor=white)
- **Google**: Use the `site:` operator. For example, search for `site:*.example.com`.
- **Bing**, **Yahoo**, **Baidu**: Similar approach with `site:` operator.

## Certificate Transparency Logs
![crt.sh](https://img.shields.io/badge/crt.sh-239120?style=for-the-badge)
- Visit [crt.sh](https://crt.sh) and search for `%.example.com`.

## DNS Brute Forcing
```bash
fierce --domain example.com
dnsenum example.com
```

## Checking DNS Zone Transfers
```bash
dig axfr example.com @nameserver
```
_Replace `nameserver` with the actual DNS server of `example.com`._

## Third-Party Services
![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF?style=for-the-badge&logo=virustotal&logoColor=white)
- **VirusTotal**: [Domain View](https://www.virustotal.com/gui/home/search) for `example.com`.
- **Censys**: [Censys.io](https://censys.io/) search.
- **Shodan**: [Shodan](https://www.shodan.io/) hostname search.

## Subdomain Enumeration Tools
![Amass](https://img.shields.io/badge/Amass-000000?style=for-the-badge&logo=amass&logoColor=white)
```bash
amass enum -d example.com
sublist3r -d example.com
subfinder -d example.com
```

## Archives (Wayback Machine)
- Visit the [Wayback Machine](https://web.archive.org/) for `*.example.com`.
- https://web.archive.org/cdx/search/cdx?url=*.example.com&output=xml&fl=original&collapse=urlkey

1. This command if you have zenity installed will launch a box for you to type into if the variable "$target" is not set.
2. Use the domain like "site.com" and not "https://site.com" or "www.site.com" 
3. It will then reach out to the web archive and look for cached webpages, then retrieve the domains. You will also need httpx in path.
4. To install httpx you can do so with ```go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest```
```bash
[ -z "$target" ] && target=$(zenity --entry --text "What is your target?" --title "Set Target Variable") && echo "You have chosen: $target"; [ -n "$target" ] && curl -s 'https://web.archive.org/cdx/search/cdx?url=*.owlsec.io&output=xml&fl=original&collapse=urlkey' | grep -oP 'https?://[^/]*' | sort -u | httpx -u $target -title -tech-detect -status-code -cl -ct -location -rt -lc -wc -server -method -ip -cname -cdn -probe  -silent
```

## DNS Record Analysis
```bash
dig +short example.com
dig +short -t CNAME example.com
```

## Subdomain Takeover Tools
```bash
subjack -w subdomains.txt -t 100 -timeout 30 -o results.txt -ssl
knockpy example.com
```

## Additional Online Tools
![DNSDumpster](https://img.shields.io/badge/DNSDumpster-4636D4?style=for-the-badge)
- [DNSDumpster](https://dnsdumpster.com/)
- https://securitytrails.com/
- https://shodan.io/
- https://securitytrails.com/list/apex_domain/example.com
> **Note:** Always ensure you have permission to perform these actions on the target domain to avoid legal issues.
