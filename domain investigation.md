# Confirm registration details

Look up registration details on https://lookup.icann.org/en. The tool queries RDAP (successor to WHOIS protocol) to return structured JSON information about a domain. 

**Domain information**

Newly created or recently updated domains can be red flags. 

**Contact information**

It is common for registrant information to be redacted because of privacy protection, so this isn't a red flag by itself. 

| Info | Note |
| --- | --- |
| Handle and name | Identifying information about the registrant |
| Organization | Usually left visible when registrant is a legal entity because companies are not covered by privacy law | 

**DNS Records**

Useful web tools: 

- MXToolbox
- DNSDumpster 

| Info | Note |
| --- | --- |
| A or AAAA record | IP addresses domain points to |
| MX | who handles email |
| TXT | view SPF, DKIM and DMARC records | 
| NS | DNS provider |
| CNAME | links to other services or subdomains | 

**Reputation Checks**

Check the domain against sites like AbuseIPDB and VirusTotal 


