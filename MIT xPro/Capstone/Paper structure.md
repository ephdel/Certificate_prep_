
# What happened?

2023 continued the disturbing yet predictable trend of notable and significant cyber security breaches. The attacks on Okta and MGM Resorts in particular, both of whom were the targets in some of the most notable and successful attacks of the year, stand out as being learning opportunities for Acme.  

> TLDR:
> Both attacks appear to be examples of how good security policies and processes can be thwarted by exploiting the human element in any environment. In the MGM breach, it was the manipulation of a service-desk employee, while Okta case involved an employee breaking processes presumedly for convenience. Both companies had otherwise reasonable security stances, security minded architecture and infrastructure, and processes. 



## Okta
> This particular breach is notable as it was Okta's customers who detected the breach and then notified Okta, as opposed to Okta noticing suspicious activity and then notifying customers. Many customers are upset at Okta as they see this attack as part of a pattern, either of negligence or over-confidence. 
> 
> Customers like Cloudflare have a lot to say on the matter. The Oct. 25 2023 Wired headline by Lily Hay Newman says it all, "Okta’s Latest Security Breach Is Haunted by the Ghost of Incidents Past", emphasizing the reputational impact following a breach and the difficulty organizations may face when trying to rebuild customer trust. It also highlights the importance of reacting quickly and taking every report seriously. Okta had to be told they had been breached, they had to be told the breach was significant, they 
> 
> Part of what has made this attack hard to research is that Okta has dealt with multiple attacks in a very short period of time. This could be a symptom of the fact that they have established themselves as a leader in their area of the tech sector, but it at very least establishes a pattern. While this breach is significant enough to warrant study on its own, it is an example that needs to be studied in the context of the other known attacks on Okta, particularly the 2022 attack by Lapsus$. 
> 
> While speaking on the 2023 breach, senior security Consultant at TrustedSec Adam Chester said:
> 
> “What I find surprising in this case is that, after the 2022 breach, you'd think Okta would be on high alert for any externally exposed systems or personnel who may be targeted—and yet something has happened again,”
> 
> In March of 2023, Okta was involved in a supply chain attack when a 3rd party contractor employee (SupportLogic) had their network compromised; the contractor had stored the credentials for an Okta service account in a personal Gmail account which was compromised. In May, Lapsus$ contacted the Okta support team impersonating a Cloudflare employee and successfully reset the MFA for a compromised admin account. In November of 2023, attackers compromised LastPass and successfully extracted credentials for an account with admin access to Ticketmaster's Okta instance from stolen password vaults. In each of these cases, Okta managed to detect the breach and shut down the attack by either rotating passwords or disabling the compromised account and notifying the affected customer within 48 hours. 
> 
> Running a search for "Cloudflare response to 2023 Okta hack" on Google and Duckduckgo brings up results for October, November, 
> 

### Okta Simple Timeline
| Phase             | Date            | Event                                                                                              | Status               |
|-------------------|-----------------|----------------------------------------------------------------------------------------------------|----------------------|
| Compromise        | Jan 2023        | Attacker compromises employee Gmail; accesses service account.                                     | Active Breach        |
| Discovery         | Mar 2023        | Okta internal monitoring detects anomalous activity.                                               | Detected Internally  |
| Investigation     | Mar – Sept 2023 | Okta conducts forensic investigation, determines scope, and notifies affected customers privately. | Silent Investigation |
| Public Disclosure | Oct 2023        | Okta publicly announces the breach (and the full scope) to the wider market.                       | Public Disclosure    |


 
## MGM
	> The MGM breach 
	

MGM Timeline

| Phase | Date             | Event                                                                                                               | Status |
| ----- | ---------------- | ------------------------------------------------------------------------------------------------------------------- | ------ |
|       | September 7 2023 | Scattered Spider hacking group begin social engineering attack against IT support vendor contracted by MGM Resorts. |        |
|       |                  |                                                                                                                     |        |
|       |                  |                                                                                                                     |        |
|       |                  |                                                                                                                     |        |
|       |                  |                                                                                                                     |        |
|       |                  |                                                                                                                     |        |
|       |                  |                                                                                                                     |        |
Two separate groups have claimed responsibility for this attack, ALPHV and Scattered Spider. 

Scattered Spider (Spider) stands out among cyber-threat groups for their expertise in social engineering attacks, which they leveraged in this attack. Successfully attacked Ceasar's a week earlier for a ransom of $15 million. According to cisa.gov, more than 90% of cyber attacks begin with some version of phishing, and IBM published a report in 2022 stating that vishing attacks were 3 times more effective than other types of phishing. The majority of sources I have found state Spider launched the initial social engineering attack by using intelligence gathered from LinkedIn to identify and target MGM employees. They were able to successfully impersonate an MGM who they could reasonably assume had sufficient access within MGM to the helpdesk. That 10 minute call resulted in attackers gaining administrative privileges to MGM's Okta and Azure environments. I have not seen any mention of AI being used in this attack, including for voice-cloning, however we do not know what we do not know. 

ALPHV/Black Cat primarily operates as ransomware-as-a-service to other hackers. This group also claimed responsibility for the MGM attack but denied involvement in the Caesar's attack. ALPHV seemingly has a vendetta against MGM and has made accusations of insider trading, unethical practices, and general greed. MGM's market cap at the time was $14.4 billion which made them an attractive target. 

Times reported that someone claiming to speak for Scattered Spider had gone with a ransomware attack because they had been unsuccessful at their initial plan:  rig the slot machines to pay out more often to emulate the heist in the film Ocean's Thirteen. ALPHV/Black Cat have rejected this version of the story and have claimed full responsibility for the MGM hack. An article on the late website The Final Hop appears to have been defaced with the following message: "Tech Crunch & others: neither you nor anybody else was contacted by the hacker who took control of MGM. Next time, verify your sources more thoroughly, or at the very least, give some hint that you do."

Because both groups have claimed responsibility, so it is unclear if either group is lying about their involvement or if both groups did carry out overlapping attacks on the same target. It is also possible that ALPHV may have sold their software to Spider, and then piggybacked their way in. Not all sources agree, but we do know:


- An MGM employee was impersonated to gain admin access using information gathered from LinkedIn
- MGM's IT security team detected anomalous traffic patterns, which ALPHV claims was password sniffing on Okta's servers
- The attack patterns each are known for are present in this incident 
- Ransomware was delivered to over 100 ESXi hypervisors
- Data was exfiltrated from MGM, ALPHV have not confirmed if that data included any PII
- The attack affected 12 different resort properties, disabling ATMs, digital door keys, slot machines, TVs, and websites. 
 

MGM ultimately paid over $100 million in ransom, lost $8.4 million in profits per day while trying to recover, and paid an additional $10 million regulatory fee. The total damages don't stop there as MGM is also no the subject of several class-action lawsuits alleging that "they failed to protect PII data after being advised by Okta about targeted social engineering tactics against the company (Jones, 2023)." The reputational damage to the MGM brand can't be overstated. 






## Two very different responses

**Okta Response**

A primary reason this attack stands out is because Okta took an unusual amount of time to respond to the cited breach, which is a break from their otherwise industry leading pattern of 24-48 hours.

Okta suggested the customers strip vulnerable session information from HAR files, 

Jake Williams, former NSA hacker and current faculty at the Institute for Applied Network Security said "It's unfortunately common for service providers of any size to have trouble believing they are the source of an incident until definitive proof is offered, there's a pattern here with Okta, and it involves outsourced support." He also notes that one of the remediations Okta suggested to customers in the wake of the recent incident—carefully removing support session tokens that could be compromised from troubleshooting data—is not realistic.

Jake adds “Okta's suggestion—that somehow the customer must be responsible for stripping session tokens from the files they specifically request for troubleshooting purposes—is absurd,” he says. “That's like handing a knife to a toddler and then blaming the toddler for bleeding.”



**MGM Response**
Ransomware attacks are disruptive by design; they are intended to completely halt operations or an individual or organization until the ransom is paid. MGM had no choice but to immediately begin responding and recovering as the effects of the attack were very publicly visible. MGM security quickly shut down affected systems in an attempt to preserve protect what they could. MGM says in their statement to the SEC on September 12, 2023 that they quickly involved law enforcement. Their response timeline indicates a well-structured incident response plan. The weakest link in MGM's defenses was ultimately the aspect of cybersecurity that is least likely to be discussed in awareness training. 



# Organizational, technical, and governance issues contributed to breaches
- How could AI have amplified the attack and how might they be used to do so in the future?

	> MGM: AI-empowered Vishing enable enhanced voice-impersonation, allowing attackers to be more convincing

# Root cause analysis
- Okta
- MGM

## What we don't know
It is critical to understand what we do not know about each of these attacks, as some details are missing from the official responses and case studies.  

### Okta
- Initial Gmail vector - Not disclosed to prevent copycats. This could have been the result of a phishing attack, password stuffing, password spraying, 
- Exact permission scope of compromised account was redacted for security makes it hard to quantify the true damage potential, so we don't know how much worse this attack *could* have been
- Exact count of affected customers ended up being the exact opposite of Okta's initial statements, the true scale of the breach being revealed through additional forensic investigation. In October they said 1% but in November admitted the number was 99.6%
- While the disclosure happened in October, the initial breach may have happened in January. This extended gap is perhaps the most notable aspect of this case
- 


### MGM Resorts



# What were the major missteps in response processes and how did these mistakes compound the damages?








# What would you have done differently?

MGM
> Require *additional* verification for:
	- Accounts which hold specific roles
	- Certain combinations of resets (password + MFA)
	- 

Verification could come in the form of requiring the caller to respond to a challenge question, or having a second service desk employee involved similar to military 2-key turn procedures 

Okta
	> Require secure password managers to ensure employees have fewer friction points that could lead to breaking process
	> 	Password managers should be scanned and verified to store passwords locally in encrypted containers
	> Review and refine Third-party Risk Management strategies (TPRM). The fact that in two very similar hacks, credentials for Okta service accounts were stolen from personal Gmail accounts indicates that there is a serious gap in Okta's internal secret-management tools. Requiring the use of a secrets manager for *all* employees and contractors could theoretically have preempted storing secrets in a personal email account. 
	>  



# What specific defensive measures could have prevented these breaches or minimized their impact?


- technical controls
- process improvements

# What offensive security measures could have identified these vulnerabilities before they were exploited?

Very little information regarding the details of the MGM employee 

- Social engineering training and random spot-checks to 
- 


# What key lessons can we apply. to our own environment? How should we adjust our security strategies to address AI-enhanced threats?


