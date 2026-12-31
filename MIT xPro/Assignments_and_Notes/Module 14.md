
# Required assignment 14.1

Choose 5 network technologies. For each, answer the following:

````Questions
1. What role does this technology or concept play in network security? Explain its impact and importance to a network security administrator and an organization's security apparatus.


2. How does this technology function? How does it recognize threats (i.e., heuristics, signature, behavior, data mining, and sandbox)? How can an attacker try to bypass this technology?


3. Which of the six functions of the NIST cybersecurity framework (govern, identify, protect, detect, respond, and recover) does this technology involve? Note that the technology may operate in multiple functions depending on its configuration. If that is the case, please explain.
````


IDS/IPS
Load Balancer
Port Security
Network segregation/segmentation
Network access control (NAC)

## IDS/IPS
### 1. What role does this technology or concept play in network security?

Both systems monitor network traffic for suspicious activity and either alert administrators or block/shut-down the connection in real-time. A network administrator may not be able to consistently check system or network logs to look for anomalies and certainly can't do so 24/7. IDS/IPS systems can alert an administrator to an attack and react on the administrators behalf based on pre-configurations. Where to place an IDS/IPS in the network stack also requires some planning, as an IDS should sit outside the network path while still being connected so as to monitor traffic, while an IPS should be placed in-line with traffic so that blocked connections don't have possible alternate routes. This effectively allows the technology to function as a force-multiplier by increasing the range of effect for an individual administrator to cover a much larger network than they would otherwise be able to support. 


### 2. How does this technology function? How can an attacker try to bypass this technology?
Both technologies use signature based and/or anomaly-based detection depending on the configuration. Signature based detection compares traffic patters against a database of known attack patters to establish if there is a comparable pattern. Anomaly based detection works by comparing traffic patterns against a previously established known-good state to see where there are deviations from the norm. Anomaly based detection has the benefit of learning as it is used as the sample size grows. Administrators will usually consolidate devices of a particular type or common function. As a basic example, 192.168.1.x addresses might be reserved for critical servers and unable to talk to another range (192.168.2.x) reserved for IoT devices. 

Types of IDS

Network based and host-based. Both provide similar functions but for very different scopes. Network based may monitor an entire network, a group of subnets or individual network segment.
A Host-based IDS is generally configured to monitor traffic for individual devices. This can be especially helpful for identifying an external attacker attempting to gain control over a critical system. 



Types of IPS
Similar to an IDS, an IPS can also be either Network or Host based. 

Where they differ is that an IPS may also offer features like deep-packet inspection, where the contents of each network packet is analyzed, or automated-response, where the IPS can drop  or reset the connection entirely. An IPS can also completely block traffic to/from a specific address/source. 


An attacker might try to bypass an IDS/IPS by using forged certificates to impersonate a high-privilege user or admin, or they may use more subtle routes like splitting payloads into smaller packets to hide their malicious nature or using polymorphic code to create unique attack patters that are harder for signature based systems to identify. Attackers could also manipulate source ports in order to avoid their payloads getting flagged. 

### 3. Which of the six functions of the NIST cybersecurity framework (govern, identify, protect, detect, respond, and recover) does this technology involve?


I think the IDS/IPS falls under the detect, protect, and respond functions. When properly configured, the device should protect accessibility and resources by accurately detecting and effectively responding to possible threats. 




## Load Balancer
### 1. What role does this technology or concept play in network security?
Load balancers are usually placed directly in-line with the network stack and enhance the overall security of the network by working as a reverse proxy, managing and filtering traffic that passes through it. Because they are active devices, non-static load balancers will regularly check the health of managed servers and can be an indication of an attack in progress by reporting failures. Load balancers will sometimes include features like web application firewalls, which can block SQL injection and XSS attacks. 

### 2.What is load balancing and how load balancers work

Basics of load balancing
There are hardware based load-balancers and software based load balancers

Load balancers receive the request and assign it to a linked server, repeating this process for each request and selecting a server based on a number of algorithms. 

Static load balancers distribute requests without considering the current state of the system/network. Static balancers are not aware of what each servers state/status is and instead assign requests based on pre-determined plans (request 1 to server 1, request 2 to server to, request 3 to server 1, etc.) Very quick and easy to set up but also leads to inefficiencies. 

Round-Robin and client-side random load balancing are common forms of static load balancing. 

Dynamic Load balancing works by taking into account the current availability of each server and the over-all network/system. Dynamic balancers shift traffic away from over-utilized servers to under-utilized servers. Dynamic balancers can use a number of algorithms and is more difficult to configure. 

Examples of dynamic balancing:
- Least-Connection
- Weighted Least-Connection
- Resource Based
- Geo-location

Attackers might consider a number of options to bypass load balancers. Common exploits would include DDoS attacks to overwhelm load-balancers, exploiting misconfigurations to gain access to connected systems, man-in-the-middle attacks where there is insufficient encryption to alter data passing through load-balancers, session hijacking to gain access to connected but restricted resources. These attacks can be stopped or mitigated by enforcing MFA, detailed logging, strong encryption protocols, rate limiters and traffic shaping, and properly hardening the system configuration.  

#### Layer 2 load balancing
Ensures stability by preventing loops. Utilizes balancing protocols like LACP. 

LACP combines multiple physical links into a single logical connection. Hash based algorithms to evenly distribute traffic across servers, particularly in data centers

#### Layer 3 Load balancing
Equal-Cost Multi-Path (ECMP) is a technique that distributes traffic across multiple equal-cost paths to the goal of evenly distributing traffic to maximize efficiency and minimize bottlenecks

#### First Hop Redundancy Protocols (FHRP)
FHRPs (including Hot Standby Router Protocol (HSRP) and Virtual Router Redundancy Protocol (VRRP) allow multiple physical or virtual routers to share a single virtual address and automatically reroute traffic across routers if it detects a failure. Not all FHRPs have load distribution features, so they are not interchangeable in the way that other load-balancers might be.


### Layer 4-7 Load Balancing
F5 BIG-IP Local Traffic Manager (LTM) use a number of algorithms to determine the best load-balancing strategy. F5 LTMs manage traffic at the application layer. 

Round Robin
Least Connections
IP Hash

### **WAN Load Balancing**

Connects and manages traffic from geographically dispersed locations. This is valuable for systems and services that require high availability and fast response time that cannot be impacted by location. Good examples of these are AWS services, multiplayer gaming, video streaming like netflix/youtube/disney/etc

### 3. Which of the six functions of the NIST cybersecurity framework (govern, identify, protect, detect, respond, and recover) does this technology involve?

I think that the process of choosing load balancers falls into the identify function, while the benefits fall into the detect, protect, and respond functions, particularly in the context of attacks like DDoS's. 

Choosing a load balancer type and configuration should be driven by identifying your organizations current needs and risks. A properly configured load balancer should be able to protect organization availability and resources by detecting and intelligently handling/responding to attacks in real time. 



## Port Security
### 1. What role does this technology or concept play in network security? Explain its impact and importance to a network security administrator and an organization's security apparatus.

Port security is the act/process of managing access to specific ports on a system. A system administrator needs to be aware of the needs of their environment, such as which ports are required to be open, to be effective in closing off or monitoring access to non-required ports. 

Port security can either be managed manually, or through automation and dynamic systems. The net impact is that it is both a point of labor and the overall strategy for the organization. Manually managed port security can be achieved a number of ways; an administrator might manually connect to each device and disable specific ports or port ranges. They could also use a tool like Ansible to apply configuration changes to many devices at once to respond to emerging threats. Another example might be specific ports being disabled in the configuration image, so that all new devices are stood up using that known-good baseline configuration. 

Port security is both a necessary and foundational component of system hardening, as well as a compliment to other security measures like ACLs and Firewalls. 

### 2. How does this technology function? How does it recognize threats (i.e., heuristics, signature, behavior, data mining, and sandbox)? How can an attacker try to bypass this technology?

Port security at the local level is usually a static and configured in advance, however an IDS/IPS solution can be used to provide dynamic port security for a network environment. 

Attackers will often look for misconfigured firewalls to see if the barrier might actually allow traffic through the closed ports. Alternatively, attackers might use protocols like HTTP or DNS as they are necessary protocols and cause serious disruptions at worst or limitations at best to the overall network. 


### 3. Which of the six functions of the NIST cybersecurity framework (govern, identify, protect, detect, respond, and recover) does this technology involve? Note that the technology may operate in multiple functions depending on its configuration. If that is the case, please explain.

Port security falls under the govern, identify, and protect functions, and in some situations the detect and respond functions. 




## Network segregation/segmentation

### 1. What role does this technology or concept play in network security? Explain its impact and importance to a network security administrator and an organization's security apparatus.
Isolating systems to segmented networks limits attackers by making it harder to move laterally through the larger network. As an example, gaining access to an exploitable IoT system on one isolated network segment has less value if that device is unable to communicate with a critical system; an un-secured smart light is then less likely to help an attacker gain access to sensitive data. 


### 2. How does this technology function? How does it recognize threats (i.e., heuristics, signature, behavior, data mining, and sandbox)? How can an attacker try to bypass this technology?

Network architects normally plan out network segments when designing or overhauling the organizations overall network based on the needs of the organization. Because a poorly designed network comes with serious performance and reliability, design decisions should reflect the requirements of all connected systems and be appropriately compartmentalized. This is increasingly done using software solutions like VLANs as opposed to having physically separated networks, but governments and defense contractors are an example of cases where networks my be fully and physically disconnected from the outside world. 

Administrators will usually consolidate devices of a particular type or common function, and can sometimes set pre-defined rules for devices to be automatically assigned to a subnet based on relevant variables; manufacturer ID, device AV signature version, serial number range, etc. As a basic example, 192.168.1.x addresses might be reserved for critical servers and unable to talk to another range (192.168.2.x) reserved for IoT devices.  

Hackers would need to base their strategies based on their entry point and what that specific entry point can and cannot communicate with and what network traffic that device can listen to. An ideal target to a hacker might be the network hardware itself as it would usually mean bypassing the segments and allow for lateral movement at that network level; the routers, switches, WAPs, etc. A similar strategy an attacker might use is spoofing a network switch in the hopes of establishing a trunk-connection to the routing level and gain visibility to all of the networks simultaneously. 


If the network hardware was not directly accessible to an attacker, they might look for a smart device as an entry point to capture network traffic for a packet sniffer, and then parse the data for strings like IP or MAC addresses. If they are able to gather and process device identifiers, they might try to spoof an address they know to be on their target subnet. 



### 3. Which of the six functions of the NIST cybersecurity framework (govern, identify, protect, detect, respond, and recover) does this technology involve? Note that the technology may operate in multiple functions depending on its configuration. If that is the case, please explain.

Network segmentation represents the govern, identify, and protect functions of the NIST framework. Designing the network and correctly implementing segments requires identifying the connectivity needs of every user and device, even deciding which devices won't be allowed on the network, and the imposed limitations limit the scope of the available attack surface. 




## Network access control (NAC)


### 1. What role does this technology or concept play in network security? Explain its impact and importance to a network security administrator and an organization's security apparatus.
NAC allows for an organization to set granular control over who and what device has access to the network. It reduces the risk of data breaches by limiting access to a list of allowed devices. It is a fundamental control mechanism that 

NAC is valuable to administrators who need to authorize access to the network or network resources at the device level, which is useful for organizations with BYOD policies as some users might be authorized to access a resource but only with specific or secured devices.



### 2. How does this technology function? How does it recognize threats (i.e., heuristics, signature, behavior, data mining, and sandbox)? How can an attacker try to bypass this technology?

The core of NAC is the allowed list, which control systems use to verify against before granting network access to a device. It is a key component of Zero-trust security models, and forces constant verification of devices and users by requiring identification for each network request. A NAC can actually be somewhat dynamic and automatically recognize and add new hosts based on pre-defined policy settings. 

The most common tactic to bypass NAC that I found was MAC spoofing; where an attacker is able to gather enough information about the environment to ascertain the MAC address of a device likely to automatically be on the NAC allowed-list. VOIP phones in particular are a good example, as many models often lack the ability to reportable device states like AV definitions and are usually connected to an organizations primary physical LAN. 



### 3. Which of the six functions of the NIST cybersecurity framework (govern, identify, protect, detect, respond, and recover) does this technology involve? Note that the technology may operate in multiple functions depending on its configuration. If that is the case, please explain.

The NAC list falls under the identify and protect functions. The configuration process requires an audit of an organizations devices to be added to the requisite list, and it is a functional shield against attackers in that it adds a layer of security for the organization. 





