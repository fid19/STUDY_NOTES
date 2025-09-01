b Nmap scanning techniques
- Host Discovery
- Port Scanning
- Service Enumeration and Detection
- OS detection
- Scriptable interaction with the target service (Nmap Scripting Engine)

```shell-session
fid19@htb[/htb]$ nmap --help

<SNIP>
SCAN TECHNIQUES:
  -sS/sT/sA/sW/sM: TCP SYN/Connect()/ACK/Window/Maimon scans
  -sU: UDP Scan
  -sN/sF/sX: TCP Null, FIN, and Xmas scans
  --scanflags <flags>: Customize TCP scan flags
  -sI <zombie host[:probeport]>: Idle scan
  -sY/sZ: SCTP INIT/COOKIE-ECHO scans
  -sO: IP protocol scan
  -b <FTP relay host>: FTP bounce scan
<SNIP>
```

| -sn                    | Disables port scanning                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| -Pn                    | Disable echo requests                                                                      |
| --packet-trace         | Shows all packets sent and received                                                        |
| -PE                    | Performs the ping scan by using ICMP 'Echo requests' against the target                    |
| --reason               | Displays the reason for specific result                                                    |
| --disable-arp-ping     | Disables ARP pings                                                                         |
| -n                     | Disables DNS resolution                                                                    |
| -F                     | Scans top 100 ports                                                                        |
| -sU                    | Performs a UDP scan                                                                        |
| --stats-every=5s       | number of seconds we want to be updated with the scan result                               |
| -D RND:5               | Generates five random IP addresses that indicates the source IP the connection comes from. |
| -e tun0                | Sends all request through the specified interface                                          |
| --dns-server <ns>,<ns> |                                                                                            |
| --source-port 53       |                                                                                            |


| State            | Description                                                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| open             | Indicated the connection to the scanned port has been established                                                              |
| closed           | The packet received back contains an RST flag.                                                                                 |
| filtered         | Nmap cannot directly identify if the scanned port is open or closed                                                            |
| unfiltered       | occurs only during TCP-ACK scan and means that the port is accessible, but it cannot be determined whether it is open or close |
| open\|filtered   | If we do not get a response for a specific port, Nmap will set it to that state.                                               |
| closed\|filtered | impossible to determine if the scanned ort is closed or filtered by a firewall                                                 |

## Saving the Results

- Normal Output (-oN) .nmap file extension
- Grepable Output (-oG) .gnmap file extension
- XML output (-oX) .xml file extension

We can convert out XML output to HTML using the **xsltproc** tool to make it easy to read for non technical people


## Nmap Scripting Engine

| Category  | Description                                                                                             |
| --------- | ------------------------------------------------------------------------------------------------------- |
| auth      | Determination of authentication credentials                                                             |
| broadcast | Scripts, which are used for host discovery by discovering                                               |
| brute     | Executes scripts that try to log  in to the respective service by brute-forcing with credentials        |
| default   | Default scripts executed by using the -sC option                                                        |
| discovery | Evaluation of accessible services                                                                       |
| dos       | These scripts are used to check services for denial of service vulnerabilities                          |
| exploit   | Exploit known vulnerabilities for the scanned port                                                      |
| external  | Scripts that tries to exploit known vulnerabilities for the scanned port                                |
| fuzzer    | This uses scripts to identify vulnerabilities and unexpected packet handling by sending differnt fields |
| intrusive | scripts that negative affect the target system                                                          |
| malware   | Checks if some malware infects the target system                                                        |
| safe      | Defensive scripts that do not perform intrusive and destructive access.                                 |
| version   | Extension for service detection                                                                         |
| vuln      | Identification of specific vulnerabilities                                                              |

```shell-session

# Default Scripts
sudo nmap <target> -sC

# Specific script category
sudo nmap <target> --script <category>

# Defined Scripts
sudo nmap <target> --script <script-name>,<script-name>

# Nmap - Specifying Scripts

sudo nmap 10.129.2.28 -p 25 --script banner,smtp-commands

```

Nmap also gives us the ability to scan our target with the aggressive option (-A). This scans the target with multiple options service detection, OS detection, traceroute, default scripts (-sV, -O, --traceroute, -sC)

## Performance

| Scanning Options      | Description |
| --------------------- | ----------- |
| --initial-rtt-timeout |             |
| --max-rtt-timeout     |             |
| --max-retries         |             |
| --min-rate            |             |
| -T 0 - 5              |             |
|                       |             |

## Firewall and IDS/IPS Evasion

A firewall is a security measure against unauthorized connection attempts from external networks. 
IDS scans the network for potential attacks, analyzes them, and reports any detected attacks.
IPS takes specific defensive measures if a potential attack should have been detected.
IDS detect and alerts, IPS detect and block

## DNS Proxying
