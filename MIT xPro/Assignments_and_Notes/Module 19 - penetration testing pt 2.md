ATP: Advanced persistent threat

 red team vs. Blue team

Approach for detecting ATP'S

- warn blue team about exercise and timing
- provide no into to red team about security
- direct pen testers to use a high degree of stealth to more effectively mimic an ATP attack
- require red team to document every step of it's tactics

Prohibit denial of service tactics to prevent any disruption to normal business operations

Might allow phishing or spear- phishing, masquerading, session hijacking, hash attacks,

Password cracking, or account modifications at the domain controller level


Planning stage:
- Involves no testing
- Is about clarifying details
- Is about denoting terms and conditions and seeking approval for the pen test
- is often nicknamed the "rules of engagement"

Goals:
- To assess people, processes, and technology
- To discover if security controls adequate

The objective of a PCI test can include the following:
Can a bad actor obtain identities along with payment information to abuse and defraud the payment card?

What specific payment card data is relevant (the primary account number, expiration date, card verification value, zip code, etc. )?

Health care pen test example objectives:
- Electronic medical records and violate privacy of protected health 
- Change or corrupt information that might endanger a life
- Insert a medical record and abuse  insurance information
- Computer driven medical technology and disrupt medical care
- Alter the delivery of radiation or chemo-therapy or oxygen to endanger a life

More sample objectives:
- Is our boundary control structure adequate to keep bad actors out?
- Could an authorized account holder get access to restricted resources?
- Will our employees recognize and report social engineering attacks?
- Can a bad actor break into our data center, telecoms closets, or our branch offices inside leased buildings to obtain access to our infrastructure?

Scope defines the target of the pen test and for the refines the objectives and limitations

White box vs black box pen testing
Wb: the team has network credentials and systems access, potentially full internal access or privileged access 
Bb: double blind- team has no information about the environment and notification is not provided to network, security, or systems admins to more accurately emulate an external attack and evaluate candid responses

# Recon Phase / Discovery Phase

Context: External origin, no existing pre-information

If going to do both internal and external pen tests, start with external first as it yields more accurate results, going the other way has the potential to limit the value of gathered data

**Sub-phases of Discovery process**
- Recon
- Enumeration
- Vulnerability mapping and analysis

Some pen testers combine the recon and enumeration phases

Recon is carried out by researching, collecting and analyzing information, either/both public or non-public

Some information about an entity or organization can be things they didn't intend to make available

Public sources of information might include

- Organizations websites and social media
- Social media of people and employees
- Vendor testimonials
- Discussion boards

Consider an organizations website and social media

	What does it tell you about the business and it's business information?
	Does it provide physical location/addresses, phone numbers, or email addresses?
	Does it provide details on the organizational structure?
	Does it list names and/or contact details for IT, Security, Finance, Sales, Customer service, etc?
	Does it share details about security tools or technologies in use by the organization?
	Do job postings reveal any information about security tools or technologies in use by the organization?


### **Regional Internet Registries**
https://nro.net/ - Number Resource Organization
www.arin.net/ - American Registry for Internet Numbers
https://afrinic.net- African Network Information Centre
https://www.apnic.net/ - Asia-Pacific  Network Information Center
https://www.lacnic.net - Latin America and Caribbean Network Information Center
https://www.ripe.net - Réseaux IP Européens Network Coordination Centre

# Enumeration
Aim to estimate the IT environment, it's asset, how they are organized and laid out and interconnected, communication protocols, OS versions, open ports, and services





### Related Tools
- [AircrackLinks to an external site.](https://www.aircrack-ng.org/)
- [AirSnortLinks to an external site.](http://airsnort.shmoo.com/)
- [Cain and AbelLinks to an external site.](https://www.techspot.com/downloads/2416-cain-abel.html)
- [KismetLinks to an external site.](https://www.kismetwireless.net/)
- [NetStumblerLinks to an external site.](http://www.stumbler.net/)
- [WiresharkLinks to an external site.](https://www.wireshark.org/)
- [WepAttack](https://wepattack.sourceforge.net/)


# Vulnerability Mapping/Scanning

Pen testers should consider the capabilities and limitations of their tools, devices that may be offline

Will examine an in-scope environment to identify vulnerabilities per chosen Vuln. database

will identify misconfigured systems per chosen secure baseline

Can be cited to security perimeter externally or internally (Meaning?)

Can execute without host credentials, although not always

CWE Common Weakness Enumeration

