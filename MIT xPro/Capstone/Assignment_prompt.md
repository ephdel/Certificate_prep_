# Capstone CISO Prompt
From: CISO@securefintech.com

To: You@securefintech.com

Subject: Analysis Needed: MGM and Okta Breaches — Preparing for AI-Enhanced Threats

Good morning,

I hope this email finds you well. First, congratulations on completing your advanced cybersecurity training program. Your new knowledge will be invaluable to our team as we face evolving threats.

I've been closely monitoring industry developments, particularly the rise of AI-augmented ransomware and insider threats highlighted in Mandiant’s [M-trends 2025 report Links to an external site.](https://services.google.com/fh/files/misc/m-trends-2025-en.pdf). Two cases — the MGM Resorts ransomware attack and Okta's customer support breach — have caught my attention as they represent the types of sophisticated attacks we could face.

Our CEO has scheduled a board meeting in three weeks focused on our security posture, and I need your help preparing a comprehensive response. I'm requesting two deliverables:

First, please write a three-to-four-page point paper addressing:

1. What happened in both breaches? Provide an overview of the MGM and Okta incidents, including how the attackers gained initial access and the vulnerabilities they exploited.
2. What organizational, technical, and governance issues contributed most to these breaches? How might AI have amplified these attacks, and how might it do so in the future?
3. What were the major root causes that contributed to each breach? Which specific systems or processes were vulnerable to attack?
4. What were the major missteps in the incident response processes for both organizations? How did these mistakes compound the damage?
5. If you had been heading the incident response teams, what would you have done differently?
6. What specific defensive measures could have prevented these breaches or minimized their impact? Include both technical controls and process improvements.
7. What offensive security measures (such as red teaming or penetration testing) might have identified these vulnerabilities before they were exploited?
8. What key lessons can we apply to SecureFintech's environment? How should we adjust our security strategies to address the rise of AI-enhanced threats?

Second, please prepare a slide presentation summarizing your findings and recommendations. Record a five-to-ten-minute presentation as if you were briefing our executive team.

This analysis will directly inform our security road map for the next 18 months, so your insights are critical. I've scheduled time on my calendar next Wednesday if you need to discuss any aspects of this assignment.

Thank you for your help with this important project.

Regards,

CISO

SecureFintech Inc.

# MGM & Okta Attack Breakdowns

## MGM

### TLDR

- Service desk 
- 

### 
2023 
Ransomware attack
Scattered Spider group
Total financial impact ~ 100 million
	10 million spent on consulting and legal fees following the attack

Breach began in Sept. 2023 as a result of social engineering attack
Attackers were able to disrupt hotel bookings, slot machines, and digital room key access

Vishing attack - posed as high-level employee with an urgent password reset need using details obtained through OSINT gathering

- Called helpdesk posing as legitimate user
- MFA token reset
- Password reset

MGM was using Okta at the time, attacks may have been linked in some ways - Cross-tenant impersonation attacks

	MGM and Ceasers Casino hit with similar ransomware attacks by same group in 2 week period
	

Following up a Phishing email with vishing/phone call increases chances of success by 40%

MFA bypass - Can be as simple as MFA fatigue attacks

ransomware purchased from ALPHV (pronounced 'Alpha' or 'Alpha-V'?)

95% of data breaches are caused by employee mistakes
### Timeline

- Sept. 10 '23 - Initial Compromise
- Sept. 11 '23 - Ransomware deployed
- Sept. 11-13 '23 - MGM Response
- Sept. 13 '23 - Public Acknowledgment
- Late Sept. '23 - Operational Restoration
- Oct. '23 - Security Enhancement and Investigation


### Key Vulnerabilities

Social Engineering
> Attackers focused gaining access by using social engineering to steal employees legitimate credentials, and manipulating them into sharing sensitive information

Lack of MFA
>Lack of or insufficient MFA allowed attackers to compromise additional/critical systems after initial breach


Weak Internal Access Controls
> Lack of network segmentation allowed attackers to move freely across network. Limited access restrictions allowed attackers to not only move laterally but access critical systems


Inadequate monitoring and detection
> Monitoring systems failed to detect or respond to breach, attackers able to remain on network and deploy ransomware prior to any detection or meaningful action taken

### Costs
- operational disruption
- incident response and recovery
- reputational damage
- regulatory fines and legal liabilities


### Prevention
- Enhanced employee training
- MFA
- Network segmentation and robust access controls
- Improved monitoring and threat detection
- Password managers
- 


## Okta

### TLDR
- BeyondTrust and Cloudflare reported being affected, pressed Okta to begin investigating
- Okta slow to respond - 21 days from breach to customer notification
- Okta reached $60m in class action settlement
- Service account credentials stored in personal gmail account
- Massive lost of trust due to pattern of attacks
- Attackers managed to steal tokens which represent a successful login to bypass authentication security
- Impacted nearly 200 of its clients
- Breach defined by Okta's slow response time 

### Notable affected customers

- 1Password
- BeyondTrust
- Cloudflare

### Notes
2023
attackers gained access to customer support / case management system 
	Okta workforce identity cloud (WIC)
	Customer Identity Solution (CIS)

For 97% of users - only exposed contact information was full name and email address
For remaining 3% of users had one or more of following exposed
	last login
	phone number
	username
	SAML federation ID
	company name
	job role
	user type
	date of last password change/reset

A large number of exposed accounts belong to Okta administrators responsible for integrating Okta technology in customer environment and to be wary of increased risk of phishing attacks

Notable because not all Okta admins had MFA set up on admin accounts - nearly 6% of all customers (more than 1,000 users in total)

Okta blames intrusion on employee who saved credentials for service account to their personal google account which was compromised #root_issue

	Core issue is that there were not sufficient access controls beyond simple passwords, so it only took one employee credentials being breached for the entire system to be compromised. Even with other security measures in place, attackers were able to operate using legitimate credentials stolen from a personal email account

used stolen HAR files which also contained session tokens and cookies, some with still valid sessions. These were used to activate inactive user accounts and to create new ones. Attackers then tampered with the MFA settings, adding their own tokens

Breach first identified by BeyondTrust which detected attack by leveraging the stolen HAR files
- How did they get stolen HAR files?
	- HAR files are "HTTP archive" files
	- Are particularly sensitive as they archive HTTP transactions
	- Often contain session tokens, cookies, and other authentication data
	- Attackers specifically looked for these files to extract valid session tokens
- How were the files leveraged?
- How specifically did they detect the attack?

Okta initially stated that only 1% of customers were affected, however the final number ended up being 99.6%. 

>	Bradbury said on September 28, a hacker ran and downloaded a report that contained data belonging to “all Okta customer support system users.” For 99.6% of customers, hackers accessed only full names and email addresses, according to Okta, though in some cases they may also have accessed phone numbers, usernames and details of some employee roles.



Okta breach also effected Cloudflare systems; attackers used a stolen auth token to attack the Cloudflare Okta instance, giving them an open session with admin rights within Cloudflare

Cloudflare security detected the breach in real time and immediately enacted containment measures. 


Attackers targeted BeyondTrust (BT) and Cloudflare, breach initially reported to Okta by BT after attempt to log into an in-house Okta admin account using stolen cookie from support system


```Official_timeline
Investigation Timeline

2023-09-29 1Password reports suspicious activity to Okta Support.

2023-09-29 Okta Security begins an investigation, suspecting that 1Password was most likely the victim of malware or a phishing attack.

2023-09-29 to 2023-10-02 Okta Security meets with 1Password on 9/29, 9/30, 10/1 and 10/2 in an attempt to resolve their support case.

2023-10-02 BeyondTrust reports suspicious activity to Okta Support.

2023-10-02 to 2023-10-11 Okta Security meets with 1Password and BeyondTrust multiple times from 10/2 to 10/11.

2023-10-12 A third customer reports suspicious activity to Okta Support.

2023-10-13 BeyondTrust provides Okta Security an indicator of compromise (IP address) associated with the event they reported to Okta Support on 10/2.

2023-10-16 Using the supplied IP address, Okta Security identifies a service account associated with previously unobserved events in the customer support system logs.

2023-10-17 Okta Security disables the service account and terminates associated sessions.

2023-10-17 Okta Security copies and examines all files identified in the customer support system logs that were accessed by the threat actor. 134 Okta customers or less than 1% of Okta customers had a file accessed by the threat actor.

2023-10-17 Okta Security revokes the Okta session tokens embedded in the HAR files.

2023-10-17 Okta Security investigates whether the threat actor attempted to access customer Okta instances using these files.

2023-10-18 Okta Security notifies a fourth Okta customer targeted by the adversary.

2023-10-18 Okta Security identified a gap in the logs from the customer support system, missing the final hours that the threat actor had access. A re-run query now returns a complete picture of adversary activity.

2023-10-19 Okta Security identifies additional files downloaded by the threat actor that were not previously discovered due to the delay in receiving the logs.

2023-10-19 Okta Security revokes the Okta session tokens embedded in the newly discovered HAR files that had been downloaded by the threat actor.

2023-10-19 Okta Security identifies Cloudflare as the fifth and final Okta target of the adversary.

2023-10-19 Okta alerts all Okta customers with registered security contacts, confirming if they were or were not impacted by the security incident.

2023-10-20 Okta publishes public advisory at [https://sec.okta.com/articles/2023/10/tracking-unauthorized-access-oktas-support-system](https://sec.okta.com/articles/2023/10/tracking-unauthorized-access-oktas-support-system)[](https://sec.okta.com/harfiles)

2023-10-20 to 2023-11-02 Okta is focused on helping all customers, answering their questions and rolling out remediation steps.

2023-11-02 Okta notifies all Okta customers with registered security contacts of the root cause and remediation steps.

2023-11-03 Okta publishes root cause and remediation steps at [https://sec.okta.com/harfiles](https://sec.okta.com/harfiles).
```


```Official_remediation_tasks
Remediation Tasks

1. Disabled the compromised service account (Complete)Okta has disabled the service account in the customer support system.

2. Blocking the use of personal Google profiles with Google Chrome (Complete)Okta has implemented a specific configuration option within Chrome Enterprise that prevents sign-in to Chrome on their Okta-managed laptop using a personal Google profile.

3. Enhanced monitoring for the customer support system (Complete)

Okta has deployed additional detection and monitoring rules for the customer support system.

4. Binding Okta administrator session tokens based on network location (Complete)
```

### Timeline
- Several weeks beginning in late September 2023 - intruders had access to its customer support case management system
	- Access was sufficient to give attackers ability to make changes to customer accounts - "Such as adding or modifying authorized users"
- October 2, 2023 – Detected and remediated identity centric attack on an in-house Okta administrator account and alerted Okta
- October 3, 2023 – BT asked Okta support to escalate to Okta security team given initial forensics pointing to a compromise within Okta support organization
- October 11, 2023 and October 13, 2023 – BT held Zoom sessions with Okta security team to explain why they believed they might be compromised
- October 19, 2023 – Okta security leadership confirmed they had an internal breach, and BeyondTrust was one of their affected customers and notify customers




- **Delay in confirmation**: BeyondTrust promptly informed Okta of their findings on the same day, but it took Okta more than two weeks to confirm the breach and 3 weeks to notify customer base. During this time, BeyondTrust continued to escalate the issue within Okta.

- **Cloudflare involvement**: Cloudflare, another prominent web infrastructure and security company, also detected malicious activity linked to the Okta breach on its servers. The attackers used an authentication token stolen from Okta’s support system to gain access to Cloudflare’s Okta instance, which had administrative privileges. However, Cloudflare’s security team acted swiftly to contain the threat, ensuring that no customer information or systems were impacted

### Key vulnerabilities



Attackers compromised a 3rd party contractor, attackers gained access to contractors network - BeyondTrust and Cloudflare detected suspicious activity before Okta notified them. Their internal monitoring capabilities caught what Okta’s security team missed.




# Takeaways and Analysis




# Paper structure



What happened?

2023 continued the disturbing yet predictable trend of serious  major companies suffering significant security breaches. Our focus will be on the companies Okta and MGM Resorts, both of whom were the targets in some of the most notable and successful attacks of the year. 

> TLDR:
> Both attacks appear to be examples of how good security policies and processes can be thwarted by exploiting the human element in any environment. In the MGM breach, it was the manipulation of a service-desk employee, and in the case of Okta it was an employee breaking processes presumedly for convenience. Both companies had Otherwise reasonable security stances, security minded architecture and infrastructure, and processes. 


- Okta
	> This particular breach is notable as it was Okta's customers who detected the breach and then notified Okta, as opposed to Okta noticing suspicious activity and then notifying customers. Many customers are upset at Okta as they see this attack as part of a pattern, either of negligence or over-confidence. 
	> 
	> Customers like Cloudflare have a lot to say on the matter. Wired headline says it all, "Okta’s Latest Security Breach Is Haunted by the Ghost of Incidents Past"

- MGM
	> The MGM breach 

Organizational, technical, and governance issues contributed to breaches
- How could AI have amplified the attack and how might they be used to do so in the future?

	> AI-empowered Vishing enable enhanced voice-impersonation, allowing attackers to be more convincing

Root cause analysis
- Okta
- MGM

What were the major missteps in response processes and how did these mistakes compound the damages?

What would you have done differently?

What specific defensive measures could have prevented these breaches or minimized their impact?
- technical controls
- process improvements

What offensive security measures could have identified these vulnerabilities before they were exploited?

What key lessons can we apply. to our own environment? How should we adjust our security strategies to address AI-enhanced threats?
