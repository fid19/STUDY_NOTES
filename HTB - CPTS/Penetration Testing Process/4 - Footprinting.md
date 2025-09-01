> Our goal is not to get at the system but to find all the ways to get there

> There is more that meets the eye. Consider all points of view


> Distinguish between what we see and what we do not see


> There are always ways to gain more information. Understand the target


The whole enumeration process is divided into three different levels

1. Infrastructure-based enumeration
	- Internet Presence -> The goal of this layer is to identify all possible target systems and interfaces that can be tested externally. Example includes subdomains, domains, netblocks
	- Gateway -> Identify the possible security measures protecting the company's external and internal infrastructure. Examples include Firewalls, DMZ, Proxies.

2. Host-based enumeration 
	- Accessible Services  -> Identify the reason and functionality of the target system and gain the necessary knowledge to communicate with it and exploit it for our purposes effectively. e.g. Interface, version, port
	- Processes -> Identify the internal processes, sources, and destinations associated with the services. PID, processed Data, Tasks, Source, Destination

3. OS enumeration
	- Privileges -> Identification of the internal permissions and privileges to the accessible services
	- OS Setup -> Identification about the actual OS and its setup using internal access.


SSL Certificate is the first point of presence on the internet


Another source for finding subdomain is crt.sh otherwise known as Certificate Transparency

```shell

curl -s https://crt.sh/\?q\=inlanefreight.com\&output\=json | jq .

curl -s https://crt.sh/\?q\=inlanefreight.com\&output\=json | jq . | grep name | cut -d":" -f2 | grep -v "CN=" | cut -d'"' -f2 | awk '{gsub(/\\n/,"\n");}1;' | sort -u

for i in $(cat subdomainlist);do host $i | grep "has address" | grep inlanefreight.com | cut -d" " -f1,4;done

```



Shodan can be used to find devices and systems permanently connected to the internet.

```shell-session
for i in $(cat ip-addresses.txt);do shodan host $i;done
```

Remember to also use the dig command 
```shell
dig any <site_url> @8.8.8.8
```


## Important sites

- GrayHatWarfare.com
- domain.glass

## FTP
In an FTP connection, two channels are opened. The control channel through tcp port 21 -- The client sends commands to the server, and the server returns status codes.
Data channel is established via tcp port 20, this channel is used exclusively for data transmission.
Trivial File Transfer Protocol (TFTP) is simpler than FTP, it uses udp and does not provide user authentication and other features provided by ftp.


### vsFTPd

The deafult configuration of vsFTPd cn be found in /etc/vsftpd.conf

```shell
sudo apt install vsftpd
```

In addition, there is a file called /etc/ftpusers that is used to deny certain users access to the FTP service.

**Dangerous Settings**

| Setting                      | Description                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------- |
| anonymous_enable=YES         | Allowing anonymous login                                                     |
| anon_upload_enable=YES       | Allowing anonymous to upload files                                           |
| anon_mkdir_write_enable=YES  | Allowing anonymous to create new directories                                 |
| no_anon_password=YES         | Do not ask anonymous for password                                            |
| anon_root=/homo/username/ftp | Directory for anonymous                                                      |
| write_enable=YES             | Allow the usage of FTP commands: STOR, DELE, RNFR, RNTO,MKD, RMD, APPE, SITE |


![[Pasted image 20250805145601.png]]

```shell-session
sudo nmap -sV -p21 -sC -A 10.129.14.136 --script-trace
```

### Service Interaction
```shell-session
nc -nv <ip> 21
telnet <ip> 21

# using tls/ssl, we can use the client openssl and communicate with the FTP server.

openssl s_client -connect <ip_address> -starttls ftp

```


### Server Message Block

SMB is a client-server protocol that regulates access to files and entire directories and other network resources such as printers, routers, or interfaces released for the network.

Samba, which is an alternative implementation of the SMB protocol, is developed for Unix-based OS. Samba implements the Common Internet File System.

When SMB commands are transmitted over Samba to an older NetBIOS service, connections typically over TCP ports 137, 138, and 139. In contrast, CIFS operates over TCP port 445.

```
smbclient -N -L //10.129.14.128
```

smb client also allows us to execute local system commands using an exclamation mark at the beginning (!) without interrupting the connection.

**Remote Procedure Call** - RPC is a service that helps maintain communication between different windows application.

```shell-session
rpcclient -U <username>%<password> <Target_IP>
```

| Query                    | Description                                                       |
| ------------------------ | ----------------------------------------------------------------- |
| srvinfo                  | Server Information                                                |
| enumdomains              | Enumerate all domains that are deployed in the network            |
| querydominfo             | Provides domain, server, and user information of deployed domains |
| netshareenumall          | Enumerates all available share                                    |
| netsharegetinfo \<share> | Provides information about a specific share                       |
| enumdomusers             | Enumerates all domain users                                       |
| queryuser \<RID>         | Provides information about a specific user                        |
| enumdumgroups            | Provides information about groups                                 |
| querygroup               |                                                                   |
| queryuser                |                                                                   |
| enumprivs                | Enumerating Privileges                                            |
| getdompwinfo             | Get domain password information                                   |
|                          |                                                                   |



**Bruteforcing user RIDs**
```shell-session
fid19@htb[/htb]$ for i in $(seq 500 1100);do rpcclient -N -U "" 10.129.14.128 -c "queryuser 0x$(printf '%x\n' $i)" | grep "User Name\|user_rid\|group_rid" && echo "";done
```

An alternative to this would be a python script from [Impacket](https://github.com/SecureAuthCorp/impacket) called [samrdump.py](https://github.com/SecureAuthCorp/impacket/blob/master/examples/samrdump.py)
 Other tools worth mentioning includes SMBMap and CrackMapExec, enum4linux-ng
 
```shell-session
fid19@htb[/htb]$ git clone https://github.com/cddmp/enum4linux-ng.git
fid19@htb[/htb]$ cd enum4linux-ng
fid19@htb[/htb]$ pip3 install -r requirements.txt
```


### **NFS**

Network File System purpose is to access file systems over a network and it's used between Linux and Unix systems. 

| NFSv2 | It is older but is supported by many systems and was initially operated entirely over ODP                                            |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------ |
| NFSv3 | It has more features, including variable file size and better error reporting, but it is not fully compatible with NFSv2 clients     |
| NFv4  | Includes Kerberos, works through firewalls and on the internet, supports ACLs. It also the first version to have a stateful protocol |


The NFS protocol has no mechanism for authentication or authorization. Instead, authentication is completely shifted to the RPC protocol's options. The authorization is derived from the available file system information. The server is responsible for translating the client's user information into the file system's format and converting the corresponding authorization details into the required UNIX syntax as accurately as possible.

The most common authentication is via UNIX UID/GID and  and group memberships.

Default Configurations

The /etc/exports file contains a table of physical filesystems on an NFS server accessible by the clients.

```shell
# ExportFS 

echo '/mnt/nfs  10.129.14.0/24(sync,no_subtree_check)' >> /etc/exports

systemctl restart  nfs-kernel-server

exportfs


```

| Option           | Description                                                                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| rw               | Read and Write permissions                                                                                                                |
| ro               | Read only permissions                                                                                                                     |
| sync             | Synchronous data (A bit slower)                                                                                                           |
| async            | Asynchronous data transer                                                                                                                 |
| secure           | Ports above 1024 will not be used                                                                                                         |
| insecure         | Ports above 1024 will be used                                                                                                             |
| no_subtree_check | This option disabled the cjecking of subdirectory trees                                                                                   |
| root_squash      | Assigns all permissions to files of root UID/GIS 0 to the UID/GIS of anonymous, which prevents root from accessing files on an NFS mount. |

**Dangerous Settings**

| Option         | Description                                                                                                        |
| -------------- | ------------------------------------------------------------------------------------------------------------------ |
| rw             | Read and write permissions                                                                                         |
| insecure       | Ports above 1024 will be used                                                                                      |
| nohide         | If another file system was mounted below an exported directory, this directory is exported by its own export entry |
| no_root_squash | All files created by root are kept with the UID/GID 0                                                              |


NFSv4 runs on only one UDP or TCP port 2049, NFS is based on the Open Network Computing RPC protocol exposed on TCP and UDP ports 111


**Footprinting the Service**

```shell-session
sudo nmap 10.129.14.128 -p111,2049 -sV --script nfs*

```

The rcpinfo NSE script retrieves a list of all currently running RPC services, their names and descriptions, and the ports they use.


**Show available NFS shares**
```shell
showmount -e 10.129.14.128
```


**Mounting NFS Share**
```shell
mkdir target-NFS
sudo mount -t nfs 10.129.14.128:/ ./target-NFS/ -o nolock
```

**List Contents with Usernames and Group Names**

```shell
ls -l mnt/nfs/

ls -n mnt/nfs/
```

It is important to note that if the root_squash option is set, we cannot root files


### DNS

Bind9 is often used on linux-based systems as a DNS-server.
They work with three different types of configuration files
1. local DNS configuration files
2. zone file
3. reverse name resolution files
The local configuration file (named.conf) is roughly divided into two sections, options sections and zone entries

- named.conf.local
- named.conf.options
- named.conf.log

![[Pasted image 20250808003536.png]]

A zone file is a text file that describes a DNS zone with the BIND file format/


**Dangerous DNS Settings**

| Option          | Description                                                                   |
| --------------- | ----------------------------------------------------------------------------- |
| allow-query     | Defines which hosts are allowed to send requests to the DNS server            |
| allow-recursion | Defines which hosts are allowed to send recursive requests to the DNS server  |
| allow-transfer  | Defines which hosts are allowed to receive zone transfers from the DNS server |
| zone-statistics | Collects statistical data of zones                                            |

**Footprinting DNS**

```shell
dig ns inlanefreight.htb @10.129.14.128
```

**DIG - Version Query**

```shell
dig CH TXT version.bind 10.129.120.85
```

**DIG - ANY QUERY**
```shell
dig any inlanefreight.htb @10.129.14.128
```

**SUBDOMAIN Brute Forcing**
```shell-session
for sub in $(cat /opt/useful/seclists/Discovery/DNS/subdomains-top1million-110000.txt);do dig $sub.inlanefreight.htb @10.129.14.128 | grep -v ';\|SOA' | sed -r '/^\s*$/d' | grep $sub | tee -a subdomains.txt;done
```

**Using DNS ENUM**

```shell-session
dnsenum --dnsserver 10.129.14.128 --enum -p 0 -s 0 -o subdomains.txt -f /opt/useful/seclists/Discovery/DNS/subdomains-top1million-110000.txt inlanefreight.htb
```


### SMTP

SMTP (simple mail transfer protocol) is a protocol for sending emails in an IP network. SMTP servers accept connection requests on port 25. To prevent unauthorized reading of data, the  SMTP is used in conjunction with SSL/TLS encryption (Port 465).

Newer SMTP servers also user other ports such as TCP port 587 which is used to receive mail from authenticated users/servers using the STARTTLS command to switch the existing plaintext connection to an encrypted connection

After sending an email, the SMTP client, also known as Mail User Agent (MUA), converts into a header and a body and uploads both to the SMTP server. 
The Mail Transfer Agent (MTA) checks the e-mail for size and spam and then stores it, it's also responsible for sending and receiving emails.
Mail Submission Agent (MSA) check validity i.e. the origin of the email
On arrival at the Destination SMTP server, the data packet are reassembled to form a complete email. From there, the Mail Delivery Agent (MDA) transfers it tot the recipient's mailbox


Client (MUA) -> Submission Agent (MSA) ->  Open Relay (MTA) -> Mail  Delivery Agent (MDA) -> Mailbox (POP3/IMAP)

ESMTP is an upgraded version of SMTP that supports additional features beyond the original protocol


| Command    | Description                                                                                         |
| ---------- | --------------------------------------------------------------------------------------------------- |
| AUTH PLAIN | A service extension used to authenticate the client                                                 |
| HELO       | The clients logs in with its computer name this starts the session                                  |
| MAIL FROM  | The client names the email sender                                                                   |
| RCPT TO    | The client names the email recipient                                                                |
| DATA       | The client initiates the transmission of the email                                                  |
| RSET       | The client aborts the initiated transmission but keeps the connection between the client and server |
| VRFY       | The client checks if a mailbox is available for message transfer                                    |
| EXPN       | Checks if a mailbox is available for messaging                                                      |
| NOOP       | The client requests a response from the server to prevent disconnection due to time out             |
| QUIT       | The client terminates the session                                                                   |

```shell-session
fid19@htb[/htb]$ telnet 10.129.14.128 25

Trying 10.129.14.128...
Connected to 10.129.14.128.
Escape character is '^]'.
220 ESMTP Server 


HELO mail1.inlanefreight.htb

250 mail1.inlanefreight.htb


EHLO mail1

250-mail1.inlanefreight.htb
250-PIPELINING
250-SIZE 10240000
250-ETRN
250-ENHANCEDSTATUSCODES
250-8BITMIME
250-DSN
250-SMTPUTF8
250 CHUNKING
```

The VRFY can be used to enumerate existing users on the system. However, this should not be trusted, the SMTP server may issue code 252 and confirm the existence of a user that does not exist on the system

[SMTP errors and reply codes](https://serversmtp.com/smtp-error/)

```shell-session
fid19@htb[/htb]$ telnet 10.129.14.128 25

Trying 10.129.14.128...
Connected to 10.129.14.128.
Escape character is '^]'.
220 ESMTP Server 

VRFY root

252 2.0.0 root


VRFY cry0l1t3

252 2.0.0 cry0l1t3


VRFY testuser

252 2.0.0 testuser


VRFY aaaaaaaaaaaaaaaaaaaaaaaaaaaa

252 2.0.0 aaaaaaaaaaaaaaaaaaaaaaaaaaaa
```

**Footprinting the Service**

The default Nmap scripts include smtp-commands, which used the EHLO command to list al possible commands that can be executed on the target SMTP server.

We can also use the smtp-open-relay NSE script to identify the SMTP server.


### **IMAP / POP3**

IMAP is a network protocol that allows for online management of emails directly on the server and support folder structures. it allows for local synchronization of the email client with the mailbox on the server.
POP3 only allows for listing retrieving and deleting emails.
therefore, IMAP should be used for additional functionalities such as hierarchical mailboxes at the mail server, access to multiple mailboxes and preselection of emails.


The client establishes the connection to the server via port 143.  For communication, it uses text-based commands in ASCII format.

IMAP works unencrypted and transmit commands, emails, or usernames and passwords in plain text. Encrypted connection uses the standard port 143 or an alternative port such as 993 (IMAPS).


```shell
sudo apt install dovecot-pop3d dovecot-imapd
```


**IMAP Command**

| Command                     | Description                                                       |
| --------------------------- | ----------------------------------------------------------------- |
| LOGIN username password     | User's login                                                      |
| LIST  "" *                  | Lists all directories                                             |
| CREATE "INBOX"              | Creates a mailbox with a specified name                           |
| DELETE "INBOX"              | Deletes a mailbox                                                 |
| RENAME "ToRead" "Important" | Renames a mailbox                                                 |
| SELECT INBOX                | Selects a mailbox so that messages in the mailbox can be accessed |
| UNSELECT INBOX              |                                                                   |
| FETCH \<ID> all             | Retrieves data associated with a message in the mailbox           |
| CLOSE                       | Removes all messages with the Deleted flag set                    |
| LOGOUT                      |                                                                   |

**POP3 Commands**

| **Command**     | **Description**                                             |
| --------------- | ----------------------------------------------------------- |
| `USER username` | Identifies the user.                                        |
| `PASS password` | Authentication of the user using its password.              |
| `STAT`          | Requests the number of saved emails from the server.        |
| `LIST`          | Requests from the server the number and size of all emails. |
| `RETR id`       | Requests the server to deliver the requested email by ID.   |
| `DELE id`       | Requests the server to delete the requested email by ID.    |
| `CAPA`          | Requests the server to display the server capabilities.     |
| `RSET`          | Requests the server to reset the transmitted information.   |
| `QUIT`          | Closes the connection with the POP3 server.                 |


**Dangerous Settings**

| **Setting**               | **Description**                                                                           |
| ------------------------- | ----------------------------------------------------------------------------------------- |
| `auth_debug`              | Enables all authentication debug logging.                                                 |
| `auth_debug_passwords`    | This setting adjusts log verbosity, the submitted passwords, and the scheme gets logged.  |
| `auth_verbose`            | Logs unsuccessful authentication attempts and their reasons.                              |
| `auth_verbose_passwords`  | Passwords used for authentication are logged and can also be truncated.                   |
| `auth_anonymous_username` | This specifies the username to be used when logging in with the ANONYMOUS SASL mechanism. |

**Footprinting the Service**

POP3 -> 110
POP3 + SSL -> 995
IMAP -> 143
IMAP + SSL -> 993

```
sudo nmap 10.129.14.129 -sV -p110,143,993,995 -sC
```


Connecting via cURL

```shell
curl -k 'imaps://10.129.14.128' --user user:password
```

**OpenSSL -TLS Encrypted Interaction POP3**/IMAP

```
openssl s_client -connect 10.129.14.128:pop3s
openssl s_client -connect 10.129.14.128:imaps
```



### SNMP

The Simple Network Management Protocol was created to monitor network devices. Control commands are transmitted using agents over UDP port 161 which enables the client to configure the device.
SNMP also enables the use of traps over UDP port 162. These are data packets sent from the SNMP server to the client without explicitly being explicitly requested. 

**Management Information Base (MIB)**

This ensure that SNMP access works across manufacturers and with different client-server combinations. MIB is an independent format for storing device information. It's a text file that contains a list of all queryable SNMP objects of a device listed in standardized tree hierarchy.
It contains atleast one Object Identifier (OID) which contains information about the type, access rights, and a description of the respective object. 
MIB do not contain data, but they explain where to find which information and it looks like.


**OID**

Object Identifier represents a node in a hierarchical namespace.

**SNMPv1** -> First version of the protocol. Supports the retrieval of information from network devices, allows for configuration of devices, and provides traps. However, SNMPv1 has no built-in authentication mechanism and does not support encryption


**Default Configuration**

```
cat /etc/snmp/snmpd.conf | grep -v "#" | sed -r ''/^\s*$/d'
```

**Dangerous Settings**

| Settings                                          | Description                                                                          |
| ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| rwuser noauth                                     | Provides access to the full OID tree without authentication                          |
| rwcommunity \<community string> \<IPv6 address>   | Provides access to the full OID tree regardless of where the requests were sent from |
| rwcommunity6 \<community string>  \<IPv6 address> | Same access as with rwcommunity with the difference of using IPv6                    |

### **Footprinting the Service**
 We can use tools like snmpwalk, onesixtyone, and braa. snmpwalk is used to query the OIDs with their information. Onesixtyone can be used to bruteforce the names of the community strings.
 
```shell-session
fid19@htb[/htb]$ snmpwalk -v2c -c public 10.129.14.128
```


If we do not know the community string, we can use onesixtyone and Seclists wordlists to identify these community string


```shell
sudo apt intstall onesixtyone
onesixtyone -c /opt/useful/seclists/Discovery/SNMP/snmp.txt 10.129.14.128
```

Once we know a community string, we can use it with braa to brute-force the eindividual OID and enumerate the information behind them.


```shell
sudo apt install  braa
braa <community string>@<IP>:.1.3.6.*
```


## MySQL

MySQL is an open-source SQL-relational database management system developed and supported by Oracle.


#### Default Configurationm
```shell 
sudo apt install mysql-server -y
cat /etc/mysql/mysql.conf.d/mysqld.cnf | grep -v "#" | sed -r '/^\s*/d'
```

#### Dangerous Settings
| Settings         | Description                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------------------- |
| user             | Sets which user the MySQL service will run as                                                                  |
| password         | Sets the password for the MySQL user.                                                                          |
| admin_address    | The IP address on which to listen for TCP/IP connections on the administrative network interface               |
| debug            | The variable indicates the current debugging settings                                                          |
| sql_warnings     | This variables controls whether single-row INSERT statements produce and information string if warnings occurs |
| secure_file_priv | The variable is used to limit the effect of data import and export operation                                   |


#### Footprinting the Service
```shell
sudo nmap <ip_address> -sV -sC -p3306 --script mysql*
```


**Interaction with the MySQL Server**
```shell
mysql -u root -h <ip_address>
```

The most important databases for the MYSQL server are the system schema (sys) and Information schema (information_schema). 
This system schema contains tables information, and metadata necessary for management.


## MSSQL

Microsoft SQL is Microsoft's SQL-based relation database management system.
SQL Server Management Studio (SSMS) comes as a feature that can be installed with MSSQL. This addon primary purpose is for configuration and long-term managment of databases by admins.

Client tools we can use to connect to MSSQL includes 
- mssqli-cli
- SLQ Server Powershell
- HeldiSQL
- SQLPro 
- Impacket's mssqlclient.py

| Default System Database | Description                                                                |
| ----------------------- | -------------------------------------------------------------------------- |
| master                  | Tracks all system information for an SQL server instance                   |
| model                   | Template database that acts as a structure for every new database created. |
| msdb                    | The SQL Server Agent uses this database to schedule jobs and alerts        |
| tempdb                  | Stores temporary objects                                                   |
| resource                | Read-only database containing system objects included with SQL server      |

#### Footprinting the Service

NMap has default mssql scripts that can be used to target the default tcp port 1433.
```shell
sudo nmap --script ms-sql-info,ms-sql-empty-password,ms-sql-xp-cmdshell,ms-sql-config,ms-sql-ntlm-info,ms-sql-tables,ms-sql-hasdbaccess,ms-sql-dac,ms-sql-dump-hashes --script-args mssql.instance-port=1443,mssql.username=sa,mssql.password=,mssql.instance-name=MSSQLSERVER -sV -p 1433 <ip_address>
```


We can also use Metasploit to run an auxilliary scanner called **MSSQL Ping in Metasploit**

**Connecting with Mssqlclient.py**
```shell-session
python3 mssqlclient.py Administrator@10.129.201.248 -windows-auth
```


### Oracle TNS

The Oracle Transparent Network Substrate (TNS) server is a communication protocol that facilitates communication between oracle databases and applications over networks.

**Default Configuration**
By default, the listener listens for incoming connections on the TCP/1521 port. TNS listener is configured to support various network protocols, including TCP/IP, UDP, IPX/SPX, and AppleTalk.
By default, Oracle TNS can be remotely managed in Oracle 8i/9i but not in Oracle 10g/11g.
The configuration files for Oracle TNS are called tnsnames.ora and listener.ora and are typically located in the $ORACLE_HOME/network/admin directory. This plain text file contains configuration information for Oracle database instances and other network services that use the TNS protocol.
Oracle TNS is often used with other Oracle services like Oracle DBSNMP, Oracle Databases and many more.
Oracle 9 has a default password, CHANGE_ON_INSTALL, whereas oracle 10 has no default password set. The Oracle DBSNMP service also uses a default password, dbsnmp.
Each database or service has a unique entry in the tnsnames.ora file, containing the necessary information for clients to connect to the service.

```txt
ORCL =
  (DESCRIPTION =
    (ADDRESS_LIST =
      (ADDRESS = (PROTOCOL = TCP)(HOST = 10.129.11.102)(PORT = 1521))
    )
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = orcl)
    )
  )
```

Here we have service ORCL, it's listening on port TCP/1521 on the IP address 10.129.11.102. Clients should use the service name orcl when connecting to the service. The entries can also include additional information, such as authentication details, connection pooling settings, and load balancing configurations.

The listener.ora file is a server-side configuration file that defines the listener process properties and parameters, which is responsible for receiving incoming client requests and forwarding them to the appropriate Oracle database instance.

```txt
SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (SID_NAME = PDB1)
      (ORACLE_HOME = C:\oracle\product\19.0.0\dbhome_1)
      (GLOBAL_DBNAME = PDB1)
      (SID_DIRECTORY_LIST =
        (SID_DIRECTORY =
          (DIRECTORY_TYPE = TNS_ADMIN)
          (DIRECTORY = C:\oracle\product\19.0.0\dbhome_1\network\admin)
        )
      )
    )
  )

LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = orcl.inlanefreight.htb)(PORT = 1521))
      (ADDRESS = (PROTOCOL = IPC)(KEY = EXTPROC1521))
    )
  )

ADR_BASE_LISTENER = C:\oracle
```



tnsnames.ora file resolve service name to network addresses while the listener process uses the listener.ora file to determine the services it should listen to and behavior of the listener.


Oracle databases can be protected by using PL/SQL Exclusion List (PlsqlExclusionList). It is a user created text file taht needs to be place in the $ORACLE_HOME/sqldeveloper directory, and it contains the names of PL/SQL packages that should be excluded from execution.


**Enumerating The TNS listener**

```shell-session
wget https://download.oracle.com/otn_software/linux/instantclient/214000/instantclient-basic-linux.x64-21.4.0.0.0dbru.zi

wget https://download.oracle.com/otn_software/linux/instantclient/214000/instantclient-sqlplus-linux.x64-21.4.0.0.0dbru.zip


mkdir -p /opt/oracle

sudo unzip -d /opt/oracle <zip_file_name>




```



### Setting Up

```shell-session
fid19@htb[/htb]$ wget https://download.oracle.com/otn_software/linux/instantclient/214000/instantclient-basic-linux.x64-21.4.0.0.0dbru.zip
wget https://download.oracle.com/otn_software/linux/instantclient/214000/instantclient-sqlplus-linux.x64-21.4.0.0.0dbru.zip
sudo mkdir -p /opt/oracle
sudo unzip -d /opt/oracle instantclient-basic-linux.x64-21.4.0.0.0dbru.zip
sudo unzip -d /opt/oracle instantclient-sqlplus-linux.x64-21.4.0.0.0dbru.zip
export LD_LIBRARY_PATH=/opt/oracle/instantclient_21_4:$LD_LIBRARY_PATH
export PATH=$LD_LIBRARY_PATH:$PATH
source ~/.bashrc
cd ~
git clone https://github.com/quentinhardy/odat.git
cd odat/
pip install python-libnmap
git submodule init
git submodule update
pip3 install cx_Oracle
sudo apt-get install python3-scapy -y
sudo pip3 install colorlog termcolor passlib python-libnmap
sudo apt-get install build-essential libgmp-dev -y
pip3 install pycryptodome

--2025-06-24 00:24:53--  https://download.oracle.com/otn_software/linux/instantclient/214000/instantclient-basic-linux.x64-21.4.0.0.0dbru.zip
Resolving download.oracle.com (download.oracle.com)... 23.58.104.121
Connecting to download.oracle.com (download.oracle.com)|23.58.104.121|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 79386308 (76M) [application/zip]
Saving to: ‘instantclient-basic-linux.x64-21.4.0.0.0dbru.zip’
```

Oracle Database Attacking Tool (ODAT) is an open-source penetration testing tool written in Python and designed to enumerate and exploit vulnerabilities in Oracle databases.

Using nmap to scan the default oracl TNS listener port.

```
sudo nmap -p1521 -sV 10.129.204.235 --open
```

In Oracle RDBMS, a System identifier (SID) is a unique name that identifies a particular database instance. It can have multiple instances, each with its own System ID. When a client connects to an Oracle database, it specifies the database's SID along with it's connection string.

**Nmap - SID Bruteforcing**

```shell
sudo nmap -p1521 -sV <ip> --open --script oracle-sid-brute
```

we can use odat.py to gather information about the oracle database services and its components
```
./odat.py all -s <ip_address>
```

Incase you come across an error 

>[!ERROR]
>sqlplus: error while loading shared libraries: libsqlplus.so: cannot open shared object file: No such file or directory
>
>fid19@htb[/htb]$ sudo sh -c "echo /usr/lib/oracle/12.2/client64/lib > /etc/ld.so.conf.d/oracle-instantclient.conf";sudo ldconfig

credentials found can be used with the sqlplus tool to connect to the Oracle database and interact with it.

```
sqlplus scott/tiger@<ip_address>/XE
```


We can also try using this account to log in as the System Database Admin (sysdba)

```
sqlplus scott/tiger@10.129.204.235/XE as sysdba
```

**Oracle DBMS file upload**

```shell
./odat.py utlfile -s <ip_address> -d XE -U <username> -P <password> --sysdba -putFile C:\\inetpub\\wwwroot testing.txt ./testing.txt
```


### IPMI

Intelligent Platform Management Interface is a set of standardized specifications for hardware-based host management systems used for system management and monitoring.

To function, IPMI requires the following components:
- Baseboard Management Controller (BMC) - A micro-controller and component of an IPMI
- Intelligent Chassis Management Board (ICMB) -  An interface that permits communication over chassis
- Intelligent Platform Management Bus (IPMB) - extends the BMC.
- IPMI Memory - stores things such as the system even log, repository store data and more
- Communications Interfaces -serial and LAN interfaces, ICMB and PCI management bust

**Footprinting the Service**

IPMI communicates over the 623 UDP port. Systems that use the IPMI protocol are called the Baseboard Management Controllers (BMCs).

Nmap
```shell-session
fid19@htb[/htb]$ sudo nmap -sU --script ipmi-version -p 623 ilo.inlanfreight.local
```

msfconsole

```shell-session
msf6 > use auxiliary/scanner/ipmi/ipmi_version 
msf6 auxiliary(scanner/ipmi/ipmi_version) > set rhosts 10.129.42.195
msf6 auxiliary(scanner/ipmi/ipmi_version) > show options 
```


Some unique default BMCs passwords

|Product|Username|Password|
|---|---|---|
|Dell iDRAC|root|calvin|
|HP iLO|Administrator|randomized 8-character string consisting of numbers and uppercase letters|
|Supermicro IPMI|ADMIN|ADMIN|


**Dangerous Settings**

During the authentication process, the server sends a salted SHA1 or MD5 of the user's password to the client before authentication. These password hashes can be cracked offline using hashcat mode 7300.
In the even of an HP iLO using a factory default password, we can use this Hashcat mask attack command

`hashcat -m 7300 ipmi.txt -a 3 ?1?1?1?1?1?1?1?1 -1 ?d?u`

To retrieve IPMI hashes, we can use the Metasploit IPMI 2.0 RAKP Remote SHA1 Password Hash Retrieval Module\.

```shell-session
msf6 > use auxiliary/scanner/ipmi/ipmi_dumphashes 
```



## Linux Remote Management Protocol



### SSH

Open SSH has six different authentication methods
- Password authentication
- Public-Key authentication
- Host-based authentication
- Keyboard authentication
- Challenge-response authentication
- GSSAPI authentication

**Dangerous SSH settings**

|**Setting**|**Description**|
|---|---|
|`PasswordAuthentication yes`|Allows password-based authentication.|
|`PermitEmptyPasswords yes`|Allows the use of empty passwords.|
|`PermitRootLogin yes`|Allows to log in as the root user.|
|`Protocol 1`|Uses an outdated version of encryption.|
|`X11Forwarding yes`|Allows X11 forwarding for GUI applications.|
|`AllowTcpForwarding yes`|Allows forwarding of TCP ports.|
|`PermitTunnel`|Allows tunneling.|
|`DebianBanner yes`|Displays a specific banner when logging in.|

**Footprinting the Service**

```shell-session
fid19@htb[/htb]$ git clone https://github.com/jtesta/ssh-audit.git && cd ssh-audit
fid19@htb[/htb]$ ./ssh-audit.py 10.129.14.132
```


**Change Authentication Method**

```shell-session
fid19@htb[/htb]$ ssh -v cry0l1t3@10.129.14.132

OpenSSH_8.2p1 Ubuntu-4ubuntu0.3, OpenSSL 1.1.1f  31 Mar 2020
debug1: Reading configuration data /etc/ssh/ssh_config 
...SNIP...
debug1: Authentications that can continue: publickey,password,keyboard-interactive
```

We can specify the authentication method with the SSH client option PreferredAuthentications.

```shell-session
fid19@htb[/htb]$ ssh -v cry0l1t3@10.129.14.132 -o PreferredAuthentications=password
```


### Rsync

**Scanning for Rsync**

```shell
sudo nmap -sV -p 873 127.0.0.1
```

**Probing for Accessible Shares**
```shell-session
fid19@htb[/htb]$ nc -nv 127.0.0.1 873

(UNKNOWN) [127.0.0.1] 873 (rsync) open
@RSYNCD: 31.0
@RSYNCD: 31.0
#list
dev            	Dev Tools
@RSYNCD: EXIT
```

**Enumerating an open share**

```shell
rsync -av --list-only rsync://127.0.0.1/dev
```

We could sync all files to our attack host with the command rsync -av rsync://127.0.0.1/dev. If Rsync is configured to use ssh, we include the -e ssh flag or -e ssh -p2222.


### R-Services

R-services enables remote access between Unix hosts over TCP/IP. R-services span across the ports 512, 513, and 514. The R-commands suite consists of the following programs

- rcp (remote copy)
- rexec (remote execution)
- rlogin (remote login)
- rsh (remote shell)
- rstat
- ruptime
- rwho (remote who)

| Command | Service Daemon | Port | Description                                                                                              |
| ------- | -------------- | ---- | -------------------------------------------------------------------------------------------------------- |
| rcp     | rshd           | 514  | Copy a file from the remote system to the local system and vice versa                                    |
| rsh     | rshd           | 514  | Open a shell on the remote system without login. Relies upon the trusted entries in the /etc/hosts.equiv |
| rexec   | rexecd         | 512  | Enables a user to run shell commands on remote system. Requires the use of a username and password.      |
| rlogin  | rlogind        | 513  | Enables a user to login to a remote host over the networ                                                 |

```shell-session
fid19@htb[/htb]$ cat /etc/hosts.equiv

# <hostname> <local username>
pwnbox cry0l1t3
```

```shell-session
fid19@htb[/htb]$ cat .rhosts

htb-student     10.0.17.5
+               10.0.17.10
+               +
```


**Scanning for R-Services**

```shell
sudo nmap -sV -p 512,513,514 10.10.17.2
```

Note that the hosts.equiv and .rhosts files contain a list of hosts and users that are trusted by the local host when a connection attempt is made using r-commands.

**Note:** The `hosts.equiv` file is recognized as the global configuration regarding all users on a system, whereas `.rhosts` provides a per-user configuration.

```shell
rlogin 10.10.19.17 -l htb-student
```

we have successfully logged into the htb-student account on the remote host due to the misconfiguration on the .rhosts file

**Listing Authenticated user**

```shell-session
fid19@htb[/htb]$ rwho

root     web01:pts/0 Dec  2 21:34
htb-student     workstn01:tty1  Dec  2 19:57  2:25      
```


### RDP
```shell-session
nmap -sV -sC 10.129.201.248 -p3389 --packet-trace --disable-arp-ping -n
```


A perl script named rdp-sec-check.pl can be used to identify the security setting of rdp servers based on the handshake alon

https://github.com/CiscoCXSecurity/rdp-sec-check

```shell-session
fid19@htb[/htb]$ git clone https://github.com/CiscoCXSecurity/rdp-sec-check.git && cd rdp-sec-check
fid19@htb[/htb]$ ./rdp-sec-check.pl 10.129.201.248
```

**Initiating an RDP session**

```shell-session
fid19@htb[/htb]$ xfreerdp /u:cry0l1t3 /p:"P455w0rd!" /v:10.129.201.248
```


**WinRM**

WinRM relies on port 5985 & 5986 for communication.

```shell-session
nmap -sV -sC 10.129.201.248 -p5985,5986 --disable-arp-ping -n
```

The Test-WsMan cmdlet is responsible for finding out if a remote server can be reached via WinRM.

we can also use another tool evil-winrm https://github.com/Hackplayers/evil-winrm, another penetration testing tool designed to interact with WinRM.


```shell-session
fid19@htb[/htb]$ evil-winrm -i 10.129.201.248 -u Cry0l1t3 -p P455w0rD!
```



**WMI**

WMI communication always takes place on TCP port 135 and after successful establishment of the connection, the communication is moved to a random port.

```shell-session
/usr/share/doc/python3-impacket/examples/wmiexec.py Cry0l1t3:"P455w0rD!"@10.129.201.248 "hostname"
```


