
# Mirai Botnet Attack Analysis
#
IoT attack that affected hundreds of thousands of IoT devices; scanned for internet connected devices running on ARC processors, a family of ARM processors that was introduced in 1996

Mirai attacked low-cost devices that had default passwords that may be overlooked

Botnet reported back when a device was successfully exploited, and set the devices to listen for commands from attacker's control center

botnet was able to perform massive DDoS's when targeting a single site or system

affected devices were mostly in countries like brazil

attackers DDoS'ed krebsonsecurity.com and DNS servers/domain name servers

disabled services of DynCorp, DNS servers for much of NE USA

Mirai was created by 21yo Paras Jha and 22yo Josiah White , who cofounded a company that provided protection for DDoS attacks; they were running a racket where they offered protection to companies that they were also targeting with Mirai to create artificial need for their services

The mirai botnet is mutating; its source code is being adapted and modified into new variants (ex: Okiru, the Satori, the Masuta, the PureMasuta, and the OMG strain). The OMG strain in particular was used to protect the anonymity of criminals buy being used as a custom proxy. PureMasuta weaponized a bug in D-Link devices







# 
1. **Incident summary**

Provide a concise overview of the incident/event.
 Explain how the vulnerability was exploited and what the impact was.


> IoT attack that affected hundreds of thousands of IoT devices; scanned for internet connected devices running on ARC processors, a family of ARM processors that was introduced in 1996. Mirai attacked low-cost devices that had default passwords that may be overlooked. Botnet reported back when a device was successfully exploited, and set the devices to listen for commands from attacker's control center. affected devices were mostly in countries like brazil. Mirai was created by 21yo Paras Jha and 22yo Josiah White, who cofounded a company that provided protection for DDoS attacks; they were running a racket where they offered protection to companies that they were also targeting with Mirai to create artificial need for their services


If applicable, describe how the issue was resolved and what remediation steps were taken.

The primary factor that stopped the Mirai botnet was the arrest of its creators. Mirai was created by 21yo Paras Jha and 22yo Josiah White, who cofounded a company that provided protection for DDoS attacks; they were running a racket where they offered protection to the companies they were also targeting with Mirai to create artificial need and urgency for their services. Unfortunately, the source code for Mirai is being adapted and modified into new variants (ex: Okiru, the Satori, the Masuta, the PureMasuta, and the OMG strain). The OMG strain in particular is very interesting since it is not being used in an offensive capacity; OMG was used to protect the anonymity of criminals running as a custom proxy on affected devices. 







# 2. **Analysis and reflection**

- What aspects of this incident did you find most compelling or alarming? What are your key takeaways?

> This incident is a reminder of how many low cost devices have such simplified setup processes that the default password doesn't need to be changed to function, making them vulnerable right out of the box. Attackers actions can go unnoticed for weeks, months, maybe even years since default passwords are rarely affected security patches. The OMG variant in particular caught my attention because most iterations of Mirai were used offensively and so their actions would inevitably be noticed. Researchers could look at the broadcasting IP address to trace the attack and evaluate from there. OMG would have been much harder to notice because DNS traffic is expected for network connected devices. This type of exploit would only be noticed by taking a closer look at changes to dns configuration files



- Why is security response (detection/remediation) often slower for IoT devices compared to standard personal computers (PCs)?

# 3. **Wider implications**

- What role has the Mirai botnet (or your chosen incident) played in raising industry and public awareness about IoT risks?




- In what ways has industry or government collaboration improved since these major IoT incidents?

# **Recommendations**

- - What practical steps can individual consumers take to secure their IoT devices?
    - How might security strategies differ for organizations deploying IoT at scale?
    - What is the role of regulation and government policy in improving IoT security?











##