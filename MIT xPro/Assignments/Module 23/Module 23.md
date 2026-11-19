# 23.2 The Ukrainian Power Grid Attack Analysis
Review **Case Study 2: The Ukraine Power Grid Attack** and the supporting materials given below. Drawing on your research and the video, complete the following:

## 1. Summarize the Ukrainian power grid attacks, focusing on:

- - The timeline and nature of the attacks
    - The methods used by attackers to compromise and disrupt the grid
    - The impact on Ukrainian society and critical infrastructure


**Phase 1: Recon and Intel Gathering**
March 2015: The initial compromise occurred when attackers used spear-phishing emails to deploy the BlackEnergy (BE3) malware. The goal was to focus on specific hosts which had access to target networks within the twenty-seven low-voltage energy companies operating in and around the major cities of the Ukraine known as the "oblenergos". The emails themselves contained malicious MS Office attachments which allowed BE3 to install to devices where Office macros were enabled. Attackers were able to get a foothold at all six olbernergos. 



Phase 2: 
Attackers utilize malware to explore, map, and move around networks. Attackers scanned and enumerated the compromised networks over a period of months, using BE3 and a variety of tools allowing them to move laterally between networks. Attackers used their access to create additional backdoors to facilitate and ensure they maintained access. 




**Phase 3: Credential Harvesting**
Attackers compromise the Prykarpattiaoblenergo AD server. Attackers managed to intercept passwords at Kyivoblenergo using an unknown method. Most reports on the attacker are unable to state definitively the mechanism behind used to  harvesting credentials. 



**Phase 4: Attackers establish VPN tunnel**
Attackers use the compromised credentials to create a virtual private network to establish and mask their presence across the separate oblenergo networks, including the control system network HMIs. Reports specified Remote Desktop Protocol (RDP), Remote Administrator (Radmin), and SSH. These tools are industry standards for remote support and administration, especially when , so they would not have been noticed in normal circumstances



**Phase 5: HMI Compromised**
Attackers successfully gain access to a computer which yields credentials to the HMI application. Control over the HMI application provided attackers control over "at least 17 local dispatch center HMIs, which connect to over 50 substations"  


**Phase 6 : Circuit breakers compromised**
This marks the point where attackers shift from reconnaissance to actively malicious actions. At 3:30 pm Eastern European Time (EET), attackers begin manipulating circuit breakers in the first oblenergo, and a second one minute later. The third oblenergo to be attacked was 30 minutes later. Interviews with the Ukrainian operators revealed that they were able to watch as attackers interacted with the HMI but were locked out and unable to stop them. 

At 4:10, operators at one oblenergo disabled the system using a backup HMI admin account that allowed them to begin mitigating the attack. Operators followed this up by shutting down their entire SCADA system, and disconnecting all physical network connections in and out of facilities. 


Phase 7
Attackers begin to employ a range of attacks designed to maximize the affect of the attack and ensure recovery would take as long as possible. They accomplished this by using a Telephony Denial of Service (TDoS), remotely shutting down uninterrupted power supplies (UPS), and deploying malicious firmware packages to serial-to-Ethernet devices. The malicious firmware packages were so effective that the manufacturer confirmed they were unable to fix the compromised devices. 


**Phase 8: KillDisk** 
Attackers used KillDisk malware to render systems inoperable by causing them to write random 1's and 0's to attached disks, overwriting all data and the operating systems. This tactic is doubly effective if run on systems which would be normally examined for forensic data after the attack, erasing evidence. KillDisk was set to run on reboot, which would have been an affected step that administrators would have taken to attempt to break non-persistent exploits.







## 2. Based on your analysis, provide specific recommendations for organizations operating OT and critical infrastructure to prevent or disrupt similar attacks in the future. 

Consider:

- - Improvements in network segmentation and access controls
    - Enhanced monitoring and incident response for OT environments
    - Adoption of multi-factor authentication and robust credential management
    - Staff training and awareness programs
    - Physical and cyber resilience measures to ensure rapid recovery

Part of what makes this attack a valuable case study is the fact that the oblenergos were following all standard IT practices; regular security patches, installed and updated antivirus, network segmentation, and separate admin accounts for privileged access and actions. My recommendations would be to add the following: rotating admin passwords which are locked behind robust MFA, session length requirements with MFA enforced log ins, complex passwords, and enhanced email filter rules. I would normally recommend complete network isolation/air-gapping of control systems, but this might not be completely feasible if it prevents authorized operators from accessing and controlling un-manned substations. The existing network isolation may be made more effective through isolating control system networks at the oblenergos from networks with workstations. Using a combination of NAC lists and zero trust on all networks, but especially the ISOLANs should also reduce the available attack surface. While this was not explicitly mentioned in the documentation on the attack, I would also recommend a full audit of the HMI API in case that is a tactic for future attacks. 



**Additional resources**

- [Who was behind the Ukraine power grid hack of 2015?Links to an external site.](https://www.youtube.com/watch?v=yBikWeWqXJI&t=46s)
- [Sandworm and 2022 attacksLinks to an external site.](https://thehackernews.com/2025/02/microsoft-uncovers-sandworm-subgroups.html)
- [Ukraine’s energy system under attack](https://iea.blob.core.windows.net/assets/cec49dc2-7d04-442f-92aa-54c18e6f51d6/UkrainesEnergySecurityandtheComingWinter.pdf)

# 23.3 Effective Mitigation Strategies
In this assignment, you'll use the NIST CSF 2.0 to design mitigation strategies for MechSafe Industries, addressing real-world threats to their IoT and OT systems across multiple production plants.

**Scenario**

You are a cybersecurity consultant hired by **MechSafe Industries**, a manufacturing organization with more than 500 IoT sensors and OT devices, e.g., PLCs, HMIs, and SCADA, across three production plants. The organization is currently facing the following threats:

- Unauthorized access to its SCADA system via default credentials
- Ransomware infections that are disrupting assembly lines
- DoS attacks on IoT-enabled inventory tracking systems

Your task is to design a comprehensive mitigation strategy using **NIST CSF 2.0** to address these risks. Use the framework given below to guide you:

1. Asset inventory and risk assessment (align with NIST CSF: Identify)

Perform full network audit for connected devices, matching each device to existing inventory records. Static MAC addresses can be joined to serial numbers and asset tags in the inventory database tables. The audit should produce a basic connections map grouped devices by network and sub-network, which will need to be compared against network policies to understand if specific devices are automatically placed into specific sub-nets or vlans. This is important, because while a device might connect at one facility, network rules may place automatically device on a specific vlan for security purposes (ex: setting up an AppleTV may show as a mobile device as it runs a modified version of iOS, and so it may be joined to a mobile device specific vlan if one exists). Technicians and analysts will need to physically inventory all devices against both lists to determine if there are any un-documented devices which need to be added to the inventory, or if any are missing and need additional resources to be located. This data is a good starting point and should help to identify 3 major data points; 

1. Do we have all the assets on our network we believe we have
2. Do we have any assets on our network that we didn't expect to find?
3. Are there any gaps or edge-cases that we haven't accounted for in our inventory process?

From there, any existing network rules need to be examined and logic-validated to ensure that all devices which connect to the company network are properly managed. 


4. Propose a method to create a dynamic inventory of all IoT/OT assets, including legacy systems.

To address legacy systems, many enterprise devices will have a barcode somewhere on them which correlate to a MAC address, the network identifier used to coordinate traffic to individual network interfaces, or a serial number. In an ideal setting, the imaging process for new devices should capture a devices serial number, asset tag, MAC addresses, as well as general hardware information. The MAC address can then be tied to a device-specific network authentication certificate, or be added to a Network Access Control (NAC) list which only allows network traffic to and from previously identified and approved devices.  

New devices can follow a similar system, however manufacturer packaging on some enterprise devices will include a barcode for all of identifiers used for legacy systems, so issuing a barcode reader to inventory teams as they perform asset-intake may allow for devices to be added to the NAC list before the devices are even turned on. 




5. How would you classify assets based on criticality?


Low Risk - Digital signage, break-room equipment, and any devices which may be inconvenient if unavailable but will not cause. No risk of injury or death


Medium Risk - Devices which may cause minor to significant delays, but will not cause work stoppages or increase risk of injury or death. These could be station status lights which indicate to supervisors the state of a specific station on a line, inventory location tracking, security cameras, etc. 


High Risk - Manufacturing equipment and sensors that allow them to accurately function; any of these devices being down for any period of time can cause significant delays or work stoppages. Any device that may have health and safety implications if it is not functioning correctly should be added to this list. This may include temperature or RPM sensors 




4. Segmentation and access controls (align with NIST CSF: Protect)

Network segmentation can easily make a network environment incredibly complicated if it is not well planned and documented. For this assignment, I would assign each geographical location with a logical segment, and then employ a consistent VLAN/subnet numbering convention for each identified building, type, and function. Assuming MechSafe is large enough to have multiple manufacturing locations and, like many factories, has many smaller buildings and departments, a reasonable schema might look like this:

MechSafe's Connecticut plant is logical segment 110.x.x.x while Alabama is 110.
The plants metrology department is assigned 110.167.x.x, while Logistics is 110.168.x.x
The metrology sensor that reports the ambient temperature of the lab is assigned to address range 110.168.7.x, while the employee workstations are assigned to 110.168.6.x and mobile devices are assigned to 110.168.9.x. 

Another version of this that might allow for scaling 

might involve workstations occupying 

Obviously this will need to be adjusted based on the total number of devices being managed, but it should provide a basic scaffolding to build off of. Each VLAN and subnet will need to be evaluated to determine what level of interconnectivity they should have with other network segments; workstations should probably have access to the primary network and internet, however the network segment which hosts sensors and OT should be isolated from the larger network

Devices 






5. 1. Recommend network segmentation strategies to isolate OT systems from IT/IoT networks.
    2. Outline access control policies (e.g., role-based access, MFA) for engineers and third-party vendors.

6. Secure configuration and hardening (align with NIST CSF: Protect)

7. 1. List five essential hardening steps for PLCs and HMIs.
    2. Explain how you would eliminate default credentials across all systems.

8. Vulnerability management and patching (align with NIST CSF: Respond)

9. 1. How would you address vulnerabilities in IoT devices with no vendor support?
    2. Propose a process for monthly vulnerability scans and prioritization.

10. Monitoring and incident response (align with NIST CSF: Detect/Respond)

11. 1. Suggest a monitoring strategy for OT networks using tools.
    2. How would you ensure the recovery of OT systems within four hours during an outage?  
        

12. Employee training (align with NIST CSF: Identify)

13. 1. Outline a training module for OT engineers on phishing and social engineering risks.
    2. Propose a method to test employee awareness.

**Additional resources**

- [NIST CSF 2.0Links to an external site.](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf)
- [Guide to OT securityLinks to an external site.](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf)
- [Top ways to strengthen protection for IoT devices in OT](https://www.techtarget.com/iotagenda/post/Top-ways-to-strengthen-protection-for-IoT-devices-in-OT)