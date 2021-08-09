# You have to make a decision about your lab setup: Professional or Certification seeker.<br>
<br><b>Certification seekers have few choices:</b>
<br> Sign up for lab environments that will complete all of the exam objectives. ECC charges $200 for the most complete 40 hours of continuous lab. https://store.eccouncil.org/product/ilabs-ceh/ There are other labs out there, not as good.  The amount of money you spend is directly proportional to the number of labs that you will receive and the completeness of the environment. ECCouncil's vendor support this lab environment much better than all of the others. Completeness, speed of support, and quality are the metrics you care about.

## LABS from ECC that you should NOT do:## 
<br> Most of the time the labs are good at what they do: They teach the ECC way...every once in a while, ah no.
* MOD06- system hacking
* Lab 3 - these tools do not work as you expect
* Task 1: User System Monitoring and Surveillance using Power Spy (cannot get in or out of stealth mode unless you buy)
* Task 2: User System Monitoring and Surveillance using Spytech SpyAgent - (these are end user tools not professional)
* my only argument for using them is: previously installed / living off the land?????
* Task 3: Hide Files using NTFS Streams ( as of 2021-04-29 - wrong instructions)
* Lab 4
* Task 4: Clear Windows Machine Logs using CCleaner
* If you do not know why read this:
* https://www.zdnet.com/article/avast-no-plans-to-discontinue-ccleaner-following-second-hack-in-two-years/




## The rest of this discussion is for professionals who want direction

<br><b>Professionals have many choices:</b>
<br>Time, money, and convenience are inputs to your professional setup choices. You cannot skimp on software and hardware of the testing environment because it must be very close to the real environment. We do not practice on our clients without practicing in our personal lab. This set up below is based upon 20 years of experience. Variations on this setup cost more time than they are worth. Build your own, support your own. To be clear: there is no support or troubleshooting by your instructor - if you need that see Certification seeker above.


<br>Software:

<br>GNS3, VMWARE, VRIL
<br>GNS3: Virtualizes networking equipment, operating systems, and containers.(appliances) If it can be installed virtually this tool supports installing it. You must learn how to use this environment in a quick and efficient manner to replicate the production environment you are testing. Additionally capturing packets (artifacts/proof) on segments is builtin. The best course to learn GNS3 is "Certified Associate Official Course (GNS3A)" $40 U.S.D. https://gns3.teachable.com/courses/

<br>VMWARE: There are other virtualization platforms; they do not translate or port as well as VMware. The workstation version will work for both Mac and Win environments. The professional version of VMware allows you to migrate VM's to and from the cloud more seamlessly. If you get into a situation where your local workstation does not have the horsepower for a large client test you can pull VMware images into an AWS account and use metal instances. (NOT GCE & Azure)
You can learn the workstation product on your own but when you start porting to vSphere or cloud you need a class (some are free): https://www.vmwarelearningplatform.com/HOL/catalogs/catalog/1212

<br>VRIL CISCO (GNS3 appliances): Inevitably you will encounter a route and switch environment and you will need to install Cisco virtual devices. Cisco sells a subscription that permits you to load true images into your testing environment for $199 per year. The old name for this was VIRL. https://learningnetworkstore.cisco.com/cisco-modeling-labs-personal/cisco-cml-personal

<br>Other Appliances: After reconnaissance you may find that there are other devices in the path between you and your objective. GNS3 has 136 appliances in the marketplace that require you to identify and purchase your own license. Sometimes it is a matter of signing up for a trial other times vendors like Cisco require a contract. Even if you do not find a pre-built appliance you can still build your own. The only exception so far is if the appliance vendor required a physical dongle for licensing. https://gns3.com/marketplace/appliances

<br>The next step in this process it's to install the appliances and build up the virtual machines used for testing both attacker and victim. Once you build up your library variations become a click and drag. Your base tool box for testing using Kali, Parrot or others will be 40-200GB. Your victim library will grow to 20-100 victim setups with 5-10 snapshot variations. This could easily be 20TB of storage space and a working set of 1TB.

<br> Images & Appliances:
<br>Attackers: Parrot or Kali
<br> Victims:
<br> Metasploitable 3 both Win & Lin (2-5 hours)
<br> To build your own
<br> Windows: Clients: Win10 Win8 Servers: Win12, Win16
<br> Linux: Clients: Ubun14, Servers: RPM, Debian https://en.wikipedia.org/wiki/List_of_Linux_distributions
<br> Every service that you attack in your lab must be setup by you and be as unpatched as possible. Install everything like the real world enterprise environment. Look at administrator training from the vendor. Watch youtube and see what mistakes administrators make.

Hardware: Virtual or physical

1. Amazon Web Services metal machines: if you are constantly changing your desktop setup or have under performing assets that do NOT mirror the production environment that you are going to test then AWS is your tool (sorry NOT GCE & Azure). AWS requires that you set up an account and use a great deal of Amazon storage to host your images. The good news is when you're done with the physical infrastructure: you turn it off, delete the machines and charges stop accruing. The downside is you must learn a lot about Amazon Web Services.

2. MacBook Pro +2019 16-32 gigs of RAM, 1-2TB SSD & Storage array: If you can afford it and/or you are typically disconnected from the Internet for periods of time a MBP is the way to go. For drives the thunderbolt 3 connector a must. For space 10-20 TB is the norm. You need 2 drives for fault tolerance and a third for back up.

Internet connection: big or biggest, & multiple
For testing purposes moving or building virtual images will be incredibly time-consuming. There have been many times where testers are locked out by the network defenses due to a shun or block. If you are on a tight deadline you must have a back up Internet connection and not rely on your P.O.C. for configuring the remote firewall.

If this discussion is over your head go back to the top and do Certification seekers process.

* LAB thought process
<p><b><h2>For every lab that you do, answer the following questions:<h2></b>
https://vimeo.com/503677420
<ul>
<li>What step of penetration testing are we currently performing?
</li><li>Does this give us data for other steps?
</li><li>Why are we doing this?
</li><li>Is this an input or an output for another activity?
</li><li>What is the attacker stimulus and the victim response at a packet level?
</li><li>How am I documenting this process?
</li><li>Can I reproduce this in the future?
</li><li>Can I use this again for another client?
</li></ul> 
</p><p></p><p>
<h3>Lab recordings & details necessary for exam below </h3>
</p><p>Metasploit https://vimeo.com/504988333
</p><p>  Scanning https://vimeo.com/504988333
</p><p>  System hacking https://vimeo.com/505905232
</p><p>OpenVAS Vulnerability scanning https://vimeo.com/506310903
</p><p>Nmap Scanning https://vimeo.com/506615034
</p><p>Snort IDS https://vimeo.com/506867367
</p><p>Cain & Abel Passwords (MItM & Hash dump inspection) https://vimeo.com/507285897
</p><p></p><p>==Spend > 30 min
https://tools.kali.org/information-gathering/firewalk
</p><p>Firewalk
</p><p>video 3 minutes https://learning.oreilly.com/videos/introduction-to-penetration/9781771375245/9781771375245-video234009
</p><p>Tool updated last 2004 http://packetfactory.openwall.net/projects/firewalk/
</p><p>Kali page https://tools.kali.org/information-gathering/firewalk
</p><p>Original talk as PPT: https://docs.google.com/presentation/d/1vEUnULRsVZmhXbZeeXoNhww7oD3Nvhiz8CyLJ6EO-2M/edit?usp=sharing
</p><p> Burp Suite https://vimeo.com/507769865
</p><p> hping
</p><p>Rick's 4 min. https://learning.oreilly.com/videos/tcp-ip/9781771370790/9781771370790-video167000
</p><p>kali https://tools.kali.org/information-gathering/hping3
</p><p>wiki http://wiki.hping.org/33
</p><p>IDIP Idle scan https://nmap.org/book/idlescan.html
</p><p> Aircrack-ng https://www.aircrack-ng.org/
</p><p> https://learning.oreilly.com/videos/professional-guide-to/9781771373555
</p><p> $50 Tool https://www.amazon.com/Network-AWUS036AC-Long-Range-Wide-Coverage-High-Sensitivity/dp/B01B33WU82
</p><p> $100 Real tool- not EXAM TOOL https://shop.hak5.org/products/wifi-pineapple
</p><p> Ettercap /bettercap
</p><p> https://learning.oreilly.com/library/view/metasploit-penetration-testing/9781788623179/96b846b6-2d98-4117-9063-f3bbdd28260b.xhtml
</p><p> John the Ripper
</p><p> https://learning.oreilly.com/library/view/kali-linux-2018/9781789341768/ac73dd9e-cd65-41a3-975b-d1ea91ad9e63.xhtml
</p><p> Maltego
</p><p> https://courses.maltego.com/courses/maltego-essentials-v1
</p><p> Extracting links - programming https://learning.oreilly.com/library/view/python-penetration-testing/9781787128187/ch26s03.html
</p>

# Lab list details
## These map to the ECC labs for CEHv11
### To gain access you must buy an account from ECC https://store.eccouncil.org/product/ilabs-ceh/
### Below the #- map directly to the captures on the main page
### Session 1
1. min.190	#-02	https://eccouncil.learnondemand.net/Lab/38844	Footprinting and Reconnaissance.  [Video](https://vimeo.com/562451579)
1. min.120	#-03	https://eccouncil.learnondemand.net/Lab/38845	Scanning Networks.   [Video](https://vimeo.com/562357040)
1. min.135	#-08	https://eccouncil.learnondemand.net/Lab/38846	Sniffing.   [Video](https://vimeo.com/562347091)

### Session 2
1. min.095	#-04	https://eccouncil.learnondemand.net/Lab/38853	Enumeration.   [Video](https://vimeo.com/562436914)
1. min.065	#-05	https://eccouncil.learnondemand.net/Lab/38854	Vulnerability Analysis.   [Video](https://vimeo.com/562484877)

### Session 3
1. min.190	#-06	https://eccouncil.learnondemand.net/Lab/38847	System Hacking (l3t1=FAIL).   [Video](https://vimeo.com/562359617)
1. min.040	#-11	https://eccouncil.learnondemand.net/Lab/38855	Session Hijacking.    [Video](https://vimeo.com/562333153)
### Session 4
1. min.080	#-13	https://eccouncil.learnondemand.net/Lab/38851	Hacking Web Servers.    [Video](https://vimeo.com/562334915)
1. min.190	#-14	https://eccouncil.learnondemand.net/Lab/38858	Hacking Web Applications.    [Video](https://vimeo.com/562324144)
1. min.050	#-15	https://eccouncil.learnondemand.net/Lab/38857	SQL Injection.    [Video](https://vimeo.com/562311952)

# If you want free unstructured labs
## These come in two major forms downloadable & login. They are not safe to run on production network.
### Downloadable:
Do you have a lab you can sit this in? Can you setup a web server? Do you have virtualization tool that matches image?
### General:
https://www.vulnhub.com/
### Specific to web hacking and web apps:
https://www.vulnhub.com/entry/damn-vulnerable-web-application-dvwa-107,43/
https://dvwa.co.uk/
http://www.itsecgames.com/
https://google-gruyere.appspot.com/part1
### Login:
https://www.offensive-security.com/labs/individual/
### Paid:
https://www.hackthebox.eu/
### Free:
https://overthewire.org/wargames/

http://certifiedhacker.com/ a real website with no instructions- great for recon stage. ( from eccouncil)
## Class options
* Rent: from ECC https://store.eccouncil.org/product/ilabs-ceh/ :Fast easy $199 learn for exam
* Local Lab - You have vmware/or virtualbox Download AFTER class time: links are given at end of class day
* AWS lab - You have a credit card and you know this will cost you

### Local lab
You will need to support your virtual infrastructure
Set your IP addresses to internal for victims and bounce your Kali between private and public IPs when you need items from internet. 
Required: Download kali & setup https://www.kali.org/get-kali/#kali-virtual-machines
Option 1 use my victims
Download my 2 victims URLs given in class and after class is over- the shared access goes away & they expire
Option 2  build your own victims
Follow https://github.com/rapid7/metasploitable3 2- 6 hours

### AWS victim lab based upon Metasploitable 3
* The recording is here: https://vimeo.com/565808686
* Using a public AWS  AMI image  
* ami-0ec1bc0046d6cf5c6
* The WIN image will be live until 20210817
* you still need KAlI see below

### If you need AWS account consider using the service abine.com to create an anonymous account. AWS requires this data:
* Name
* Email
* Phone
* Address
* CreditCard
* To build the new account go to  https://aws.amazon.com/resources/create-account/
### After AWS account is created
1. Login
1. Set the Region: us-west-1
1. From Services EC2
1. Images AMIs
1. Search: Public Images
1. ami-0ec1bc0046d6cf5c6
1. IF you are in the wrong region it will not show.

### You will need a kali image
* https://aws.amazon.com/marketplace/search/results?x=0&y=0&searchTerms=kali
* cost you more & you can get a gui preset for you if you choose Kali GUI Linux with Support by Techlatest.net
* You will need the tools if you choose the first option 
* https://www.kali.org/docs/general-use/metapackages/
* Installing tools as you need them slows the lab process down.
* If you do not want to mess around: but realize the cost of storage: kali-linux-everything
* If you want to do your own install GUI
* Setting up RDP with Xfce https://www.kali.org/docs/general-use/xfce-with-rdp/
* Then you must fix your errors or hit cancel every time you login
* http://c-nergy.be/blog/?p=12043 

