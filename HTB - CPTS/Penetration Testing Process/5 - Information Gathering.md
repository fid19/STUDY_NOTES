

### DNS

The HostsFile

Windows -> C:\Windows\System32\drivers\etc\hosts
Linust - /etc/hosts


Key DNS Concepts

**Zone File** -> A text file residing on a DNS server, it defines the resource records within a zone.

**Start of Authority** -> Specifies administrative information about a DNS zone, including primary name server and other parameters.

**SRV** -> Defines the hostname and port number for specific services

**PTR** -> Used for reverse DNS lookups.


```dns-zone
$TTL 3600 ; Default Time-To-Live (1 hour)
@       IN SOA   ns1.example.com. admin.example.com. (
                2024060401 ; Serial number (YYYYMMDDNN)
                3600       ; Refresh interval
                900        ; Retry interval
                604800     ; Expire time
                86400 )    ; Minimum TTL

@       IN NS    ns1.example.com.
@       IN NS    ns2.example.com.
@       IN MX 10 mail.example.com.
www     IN A     192.0.2.1
mail    IN A     198.51.100.1
ftp     IN CNAME www.example.com.
```


The "IN" in the zone file above stands for Internet. It's a class field in DNS records that specifies the protocol family. Other class values exists e.g. CH for Chaosnet, HS for Hesiod.



#### DNS Tools

- **dig** - Manual DNS queries, zone transfers and indepth analysis of DNS records.
- **nslookup** - Basic DNS queries, 
- **host** - Quick checks of A, AAAA, and MX records
- **dnsenum** - Discovering subdomains through brute-forcing attacks
- **fierce** - User-friendly interface for DNS reconnaisance, identifying subdomains and potential targets.
- **dnsrecon** -Comprehensive DNS enumeration
- **theHarvester** - Collecting email address, employee information
- **Online DNS Lookup Services**


|Command|Description|
|---|---|
|`dig domain.com`|Performs a default A record lookup for the domain.|
|`dig domain.com A`|Retrieves the IPv4 address (A record) associated with the domain.|
|`dig domain.com AAAA`|Retrieves the IPv6 address (AAAA record) associated with the domain.|
|`dig domain.com MX`|Finds the mail servers (MX records) responsible for the domain.|
|`dig domain.com NS`|Identifies the authoritative name servers for the domain.|
|`dig domain.com TXT`|Retrieves any TXT records associated with the domain.|
|`dig domain.com CNAME`|Retrieves the canonical name (CNAME) record for the domain.|
|`dig domain.com SOA`|Retrieves the start of authority (SOA) record for the domain.|
|`dig @1.1.1.1 domain.com`|Specifies a specific name server to query; in this case 1.1.1.1|
|`dig +trace domain.com`|Shows the full path of DNS resolution.|
|`dig -x 192.168.1.1`|Performs a reverse lookup on the IP address 192.168.1.1 to find the associated host name. You may need to specify a name server.|
|`dig +short domain.com`|Provides a short, concise answer to the query.|
|`dig +noall +answer domain.com`|Displays only the answer section of the query output.|
|`dig domain.com ANY`|Retrieves all available DNS records for the domain (Note: Many DNS servers ignore `ANY` queries to reduce load and prevent abuse, as per [RFC 8482](https://datatracker.ietf.org/doc/html/rfc8482)).|


![[Pasted image 20250821134925.png]]

- `;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 16449` - This line indicates the type of query (QUERY), the successful status (NOERROR), and a unique identifier (61539) 
- ;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
	- qr - Query Response flag - indicates a Response
	- rd - Recursion Desired flag - indicates recursion was requested
	- ad - Authentic Data flag - means the resolver consider the data authentic
- Question Section
	- ;facebook.com. IN A. This line specifies the question: What is the IPv4 for facebooke.com
- Answer Section
	- facebook.com. 16 IN A 163.70.151.35: This is the answer to the query. 16 represents TTL indicating how long the result can be cached before being refreshed.




## Subdomains

**Subdomain Enumeration**
This is the process of systematically identifying and listing subdomains. There are two main approaches to subdomain enumeration

Tools for brute-force enumeration
- dnsenum
- fierce
- dnsrecon
- amass
- assetfinder
- puredns

**DNSEnum**

DNS Record Enumeration, Zone Transfer Attemtps, Subdomain Brute-Forcing, Google Scraping, Reverse lookup,Whois Lookups.

```shell
dnsenum --enum inlanefreight.com -f /usr/share/Discovery/DNS/subdomains-top1million-20000.txt -r
```

In this command:

- r - this option enables recursive subdomain brute-forcing
- -f indicate a pth to the seclists wordlist
- --enum we specify the target domain we want to enumerate

### **Zone Transfer**

A DNS zone transfer is a copy of all dns records within a zone from one name server to another.

![[pako_eNqNkc9qwzAMxl9F-JSx7gV8KISWXcY2aHYYwxdjK39obGWKvBFK333ukg5aGNQnW9b3Q_q-g3LkUWk14mfC6HDb2YZtMBHyGdFR9JanCvkL-WG9vh-4C38FDeX74w52J-0oUHxQRHhjG8ca-W5mXAgy4YqpoXotM8EReygqsSxANZRJWuJOpoXSEw0gC3ku3QTfvlQLfBZh.svg]]


### Virtual Hosts

Virtual hosts are configuration within a web server that allow multiple websites or applications to be hosted on a single server.
VHost fuzzing is a technique to discover public and non public subdomains and VHoss by testing various hostnames against a known IP address.

```apacheconf
# Example of name-based virtual host configuration in Apache
<VirtualHost *:80>
    ServerName www.example1.com
    DocumentRoot /var/www/example1
</VirtualHost>

<VirtualHost *:80>
    ServerName www.example2.org
    DocumentRoot /var/www/example2
</VirtualHost>

<VirtualHost *:80>
    ServerName www.another-example.net
    DocumentRoot /var/www/another-example
</VirtualHost>
```


**Server VHost Lookup**

![[pako_eNqNUsFuwjAM_ZUop00CPqAHDhubuCBNBW2XXrzUtNFap3McOoT496WUVUA3aTkltp_f84sP2rgcdaI9fgYkgwsLBUOdkYqnARZrbAMk6oFd65HHiTd8XyPvfku9WpYA1dJ5eXS0tcW4ZOFMqJEkdU4y6vNnqul8PvRO1HKzeVFpp9KLumvbdmapAsItoy1KmRlX3_fwAXTd.svg]]


**Types of Virtual Hosting**

- Name-Based -> Relies solely on the HTTP Host Header to distinguish between websites. Has limitation with certain protocols like SSL/TLS

- IP-Based -> Assigns a unique IP address to each website hosted on the server. 

- Port-Based -> Different websites are associated with different ports on the same IP address.



**Virtual Host Discovery Tools**

- gobuster - Fast and support multiple HTTP methods, can use use custom wordlists.
- Feroxbuster - Supports recursion, wildcard discovery, and various filters
- ffuf -> Customizable wordlist input and filtering options.

The gobuster command to bruteforce vhosts

```shell
gobuster vhost -U http://<target-ip-address> -w <wordlist> --append-domain
```

Important considerations
- Use **-t** flag to increase the number of threads for faster scanning
- The **-k** flag to ignore SSL/TLS errors
- The -o flag to save the output for later analysis.

```shell-session
fid19@htb[/htb]$ gobuster vhost -u http://inlanefreight.htb:81 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt --append-domain
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:             http://inlanefreight.htb:81
[+] Method:          GET
[+] Threads:         10
[+] Wordlist:        /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt
[+] User Agent:      gobuster/3.6
[+] Timeout:         10s
[+] Append Domain:   true
===============================================================
Starting gobuster in VHOST enumeration mode
===============================================================
Found: forum.inlanefreight.htb:81 Status: 200 [Size: 100]
[...]
Progress: 114441 / 114442 (100.00%)
===============================================================
Finished
===============================================================
```



### Certificate Transparency Logs

CT logs are public, append-only ledgers that record the issuance of SSL/TLS certificates.

- Early detection of Rogue Certificates
- Accountability for Certificate Authorities
- Strengthening the WEB PKI

**How Certificate Transparency Logs Work**

- Certificate Issuance: Website owner requests an ssl/tls certificate from CA, CA verifies ownership and issues a pre-certificate.
- Log Submission: The CA submit the pre-certificate to multiple CT logs. The logs are append only.
- Signed Certificate Timestamp (SCT): Upon receiving the pre-certificate, each CT log generates a Signed Certificate Timestamp (SCT). This SCT is a cryptographic proof that the certificate was submitted to the log at a specific time.
- Browser Verification: Browser verifies the certificate to ensure the SCTs are valid.
- Monitoring and Auditing: CT logs are continuously monitored by various entities for anomalies or suspicious certificates

**Searching CT Logs**

- crt.sh
- Censys


crt.sh lookup

```shell-session
fid19@htb[/htb]$ curl -s "https://crt.sh/?q=facebook.com&output=json" | jq -r '.[]
 | select(.name_value | contains("dev")) | .name_value' | sort -u
```


- `curl -s "https://crt.sh/?q=facebook.com&output=json"`: This command fetches the JSON output from crt.sh for certificates matching the domain `facebook.com`.
- `jq -r '.[] | select(.name_value | contains("dev")) | .name_value'`: This part filters the JSON results, selecting only entries where the `name_value` field (which contains the domain or subdomain) includes the string "`dev`". The `-r` flag tells `jq` to output raw strings.
- `sort -u`: This sorts the results alphabetically and removes duplicates.


### Fingerprinting

Fingerprinting focuses on extracting details about the technologies powering a website or web application. 

**Fingerprinting Techniques**

- Banner Grabbing - Involves analyzing the banners presented by web servers and other services.

- Analyzing HTTP headers: The server header typically discloses the web server software

- Probing for Specific Responses: Sending specially crafted requests to the target can elicit unique responses that reveal specific technologies.

- Analyzing Page Content: 


- Wappalyzer
- BuiltWith
- WhatWeb
- Nmap
- Netcraft
- wafw00f

**Banner Grabbing**

```shell
curl -I inlanefreight.com
```


WafW00f

```shell-session
pip3 install git+https://github.com/EnableSecurity/wafw00f

wafw00f inlanefreight.com
```



Nikto

```shell-session
fid19@htb[/htb]$ sudo apt update && sudo apt install -y perl
fid19@htb[/htb]$ git clone https://github.com/sullo/nikto
fid19@htb[/htb]$ cd nikto/program
fid19@htb[/htb]$ chmod +x ./nikto.pl


nikto -h <ip_address> -Tuning b
```

The `-h` flag specifies the target host. The `-Tuning b` flag tells `Nikto` to only run the Software Identification modules.



### Crawling

This is the automated process of systematically browsing the World Wide Web.



### robots.txt

robots.txt is a simple text file placed in the root directory of a website (e.g., www.example.com/robots.txt

**Understanding Robots.txt Structure**

Each Record consists of two main components

1. User-Agent: Which crawler or bot the rules apply to.
2. Directives: These lines provide specific instruction to the identifies user-agent

Common Directives include:

- Disallow
- Allow
- Crawl-Delay
- Sitemap


**Well Known URIs**
The .well-known standard serves as a directory within a website's root domain. It centralizes website's critical metadata, including configuration files and information related to its services, protocols and security mechanisms.

https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml

**Popular Web Crawlers**
- Burp  Suite Spider
- OWASP ZAP 
- Scrapy (python framework)
- Apache Notch (Scalable Crawler)

**Installing Scrapy**

```shell
pip3 install scrapy
```

**ReconSpider**

```shell-session
fid19@htb[/htb]$ wget -O ReconSpider.zip https://academy.hackthebox.com/storage/modules/144/ReconSpider.v1.2.zip
fid19@htb[/htb]$ unzip ReconSpider.zip 
```

```shell-session
fid19@htb[/htb]$ python3 ReconSpider.py http://inlanefreight.com
```

Each key in the JSON file represents a different type of data extracted from the target website:

|JSON Key|Description|
|---|---|
|`emails`|Lists email addresses found on the domain.|
|`links`|Lists URLs of links found within the domain.|
|`external_files`|Lists URLs of external files such as PDFs.|
|`js_files`|Lists URLs of JavaScript files used by the website.|
|`form_fields`|Lists form fields found on the domain (empty in this example).|
|`images`|Lists URLs of images found on the domain.|
|`videos`|Lists URLs of videos found on the domain (empty in this example).|
|`audio`|Lists URLs of audio files found on the domain (empty in this example).|
|`comments`|Lists HTML comments found in the source code.|


### Search Engine Discovery

| Operator                | Operator Description                                         | Example                                             | Example Description                                                                     |
| :---------------------- | :----------------------------------------------------------- | :-------------------------------------------------- | :-------------------------------------------------------------------------------------- |
| `site:`                 | Limits results to a specific website or domain.              | `site:example.com`                                  | Find all publicly accessible pages on example.com.                                      |
| `inurl:`                | Finds pages with a specific term in the URL.                 | `inurl:login`                                       | Search for login pages on any website.                                                  |
| `filetype:`             | Searches for files of a particular type.                     | `filetype:pdf`                                      | Find downloadable PDF documents.                                                        |
| `intitle:`              | Finds pages with a specific term in the title.               | `intitle:"confidential report"`                     | Look for documents titled "confidential report" or similar variations.                  |
| `intext:` or `inbody:`  | Searches for a term within the body text of pages.           | `intext:"password reset"`                           | Identify webpages containing the term “password reset”.                                 |
| `cache:`                | Displays the cached version of a webpage (if available).     | `cache:example.com`                                 | View the cached version of example.com to see its previous content.                     |
| `link:`                 | Finds pages that link to a specific webpage.                 | `link:example.com`                                  | Identify websites linking to example.com.                                               |
| `related:`              | Finds websites related to a specific webpage.                | `related:example.com`                               | Discover websites similar to example.com.                                               |
| `info:`                 | Provides a summary of information about a webpage.           | `info:example.com`                                  | Get basic details about example.com, such as its title and description.                 |
| `define:`               | Provides definitions of a word or phrase.                    | `define:phishing`                                   | Get a definition of "phishing" from various sources.                                    |
| `numrange:`             | Searches for numbers within a specific range.                | `site:example.com numrange:1000-2000`               | Find pages on example.com containing numbers between 1000 and 2000.                     |
| `allintext:`            | Finds pages containing all specified words in the body text. | `allintext:admin password reset`                    | Search for pages containing both "admin" and "password reset" in the body text.         |
| `allinurl:`             | Finds pages containing all specified words in the URL.       | `allinurl:admin panel`                              | Look for pages with "admin" and "panel" in the URL.                                     |
| `allintitle:`           | Finds pages containing all specified words in the title.     | `allintitle:confidential report 2023`               | Search for pages with "confidential," "report," and "2023" in the title.                |
| `AND`                   | Narrows results by requiring all terms to be present.        | `site:example.com AND (inurl:admin OR inurl:login)` | Find admin or login pages specifically on example.com.                                  |
| `OR`                    | Broadens results by including pages with any of the terms.   | `"linux" OR "ubuntu" OR "debian"`                   | Search for webpages mentioning Linux, Ubuntu, or Debian.                                |
| `NOT`                   | Excludes results containing the specified term.              | `site:bank.com NOT inurl:login`                     | Find pages on bank.com excluding login pages.                                           |
| `*` (wildcard)          | Represents any character or word.                            | `site:socialnetwork.com filetype:pdf user* manual`  | Search for user manuals (user guide, user handbook) in PDF format on socialnetwork.com. |
| `..` (range search)     | Finds results within a specified numerical range.            | `site:ecommerce.com "price" 100..500`               | Look for products priced between 100 and 500 on an e-commerce website.                  |
| `" "` (quotation marks) | Searches for exact phrases.                                  | `"information security policy"`                     | Find documents mentioning the exact phrase "information security policy".               |
| `-` (minus sign)        | Excludes terms from the search results.                      | `site:news.com -inurl:sports`                       | Search for news articles on news.com excluding sports-related content.                  |



### Reconnaissance Frameworks

- FinalRecon https://github.com/thewhiteh4t/FinalRecon
- Recon-ng https://github.com/lanmaster53/recon-ng
- theHarvester https://github.com/laramies/theHarvester
- SpiderFoot https://github.com/smicallef/spiderfoot
- OSINT Framework https://osintframework.com/


**Installing FinalRecon**

```shell-session
fid19@htb[/htb]$ git clone https://github.com/thewhiteh4t/FinalRecon.git
fid19@htb[/htb]$ cd FinalRecon
fid19@htb[/htb]$ pip3 install -r requirements.txt
fid19@htb[/htb]$ chmod +x ./finalrecon.py
```

