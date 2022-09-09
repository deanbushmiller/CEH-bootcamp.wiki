# CLASS PROCESS
## At the beginning of each day:
1. Open your mindmap for each section
1. Open KALI  (after first day)

## For each module/ part of class:

1. Open the file 4-dayCEH11-Topic-Mindmaps-20210609.pdf from O' resource section or this github
1. Open the lab from [LAB-Overview-PDFs](https://github.com/deanbushmiller/CEH-bootcamp/tree/master/LAB-Overview-PDFs)
1. Open packet capture & txt files from one of these:
* [LAB-Capture-pcapng](https://github.com/deanbushmiller/CEH-bootcamp/tree/master/LAB-Capture-pcapng) 
* Cloudshark links provided in class (no local software is required)
* S# shares  provided in class

## Notes for each section

### 01
* learning how to learn the basics: phases, tools, labs, and interacting with the instructor.

### 02
* You will use only a browser and the scope given in class
* Footprinting is the ECC word for Reconnaissance
* Collect data from external sources
* Document using your copy of https://docs.google.com/spreadsheets/d/1YprfmzROSUkqpAfGRdNfcSO8mM0FarOXRJ6gg8rVGdg/edit#gid=0
* Generate a password list + a user list = make txt files, install seclist into kali
* Brute force using Instructor password list against 2 AWS host for each service in enumeration
* Capture new account logins and test standard interfaces

### 04
* Fingerprinting is the Nmap term for identification of the the O.S. and service version (Not footprinting)
* Nmap tells on its self There are some packet filtering products that block requests using Nmap's default HTTP user agent. You can use a different user agent value by setting the argument http.useragent: https://www.oreilly.com/library/view/nmap-network-exploration/9781786467454/62ae3cc1-af7b-4046-89c1-a6eaa6c0b759.xhtml

### 08
* Why is it out of order? (it matches the ECC lab numbering) You need a foundation on packets and Wireshark to make the most of the course and labs.

### 04
* NTP: DDOS reading https://www.cloudflare.com/learning/ddos/ntp-amplification-ddos-attack/

### 05
* 

### 06
* As a replacement free courses
* https://www.tutorialspoint.com/metasploit/index.htm
* https://www.offensive-security.com/metasploit-unleashed/
* If you have vmware or virtualbox / you need space & RAM
1. https://sourceforge.net/projects/metasploitable/files/Metasploitable2/
1. https://docs.rapid7.com/metasploit/metasploitable-2-exploitability-guide/
* If you have AWS Account us my AMi remotely.
1. https://github.com/deanbushmiller/CEH-bootcamp/wiki/LABS#until-20210701-if-you-want-an-aws-victim-lab-based-upon-metasploitable-3
> 1. NEW since video
> 1. Set the Region to one of these closest to you : us-west-1 / eu-west-2 / ap-southeast-1
> 1. From Services EC2
> 1. Images AMIs
> 1. Search: Public Images
> 1. Owner : 613495877740

1. https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities



### 11
* just bettercap for hijacking
* https://doublepulsar.com/rdp-hijacking-how-to-hijack-rds-and-remoteapp-sessions-transparently-to-move-through-an-da2a1e73a5f6
* https://matrix.org/blog/2019/05/08/post-mortem-and-remediations-for-apr-11-security-incident#ssh

### 13
* NSE list https://nmap.org/nsedoc/scripts/
### 14
* OWASP top 10 https://owasp.org/www-project-top-ten/
* CAPEC version of OWASP attacks https://capec.mitre.org/data/definitions/659.html
* Zoom in https://owasp.org/www-community/attacks/csrf & https://capec.mitre.org/data/definitions/62.html
* Testing for one https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/05-Testing_for_Cross_Site_Request_Forgery
* Do your own https://code.google.com/archive/p/pinata-csrf-tool/
* lab2.task4 PROCESS Reconn = wordpress site  |  Vuln research & Exploit build tool = use wpscan | Convince Admin to click file.
* research destination https://packetstormsecurity.com/files/136735/

### 15
* https://meyerweb.com/eric/tools/dencoder/
