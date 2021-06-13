My initial thought on using my professional documentation technique in the classroom was: Students become professionals, set expectations high and they will be great. My second thought was it is too much work for students. You choose.

Most penetration testing documentation tools do not consider the forensic approach; I do.

When I present a report to my client: they are always encrypted, anonymized, and easy to back up with forensic data. Forensic is a fancy way of saying we do this work scientifically and somebody else can reproduce our results independent of our actions. All reports are a looping though each scope component. They sound like this: "We did this, the result was this, the proof is this, here is the level of risk to your organization."

How - overview
Start with capturing all packets from your computer.
Ensure capture is decrypted if possible.
Record / list steps taken from any victim when you pivot (unless this is a red-team operation- no time and detected).
Support recording by having independent log tool.

We use tshark (wireshark), ping, and AWS dns logs. 
 
I ping my dns with a query that will fail. The query is documentation of the steps I take (in some cases proof of possible exfiltration).

Hopefully you will practice this in your labs with me.

You can ping DNS. It does not have to be an IP address. It can be a fully qualified domain name. That fully qualified domain name does not have to resolve. In this case it is better that it doesn't resolve because the failure is recorded as an entry in the log coming from a particular IP address. 

When you compromise a victim and you have a shell on that victim; while you are there, send a ping to your DNS server to prove you were there. Further if the client is requesting you to find a sensitive document and you can prove it by taking a small snippet and passing it to the DNS log. All of the activity that initiated from your computer will be logged in wireshark, and if it is not you can initiate things that precede the action.

How details:

When you are building out your attacker workstation you only have to do this setup once (save your based image with these settings). When you are on a temporary lab machine you have to do it over and over again (good practice/ work out your process).

One step at a time:

We start with pinging the instructor with a properly formatted failing DNS query. These queries must be unique, valid, and understandable. Since we are all doing the same labs we might be doing them on different machines and we might not be having the official lab set up we need a good convention that works for all students. 

Proper DNS query for A record with subdomains.

My syntax is the following: my-initials.Module##.LAB#.Task#.Step##.clickalab.com
On the main page there is folder with all the lab overviews.

As long as you keep your command prompt open you can use the up-arrow to retrieve the previous ping and change the step number.

Look up each of these to build your process, test it with me before class and we will discuss in class.
Ping with a packet count of 1.



