Overview:
Hackers were able to use an automated tool to check for valid domains, and collect .env files for 110,000 individual domains, exposing configuration and identity details about those environments. 

The scanning process was relatively straight forward; pick a country which allows for DNS zone transfers and then download the complete zone file, and use a python script to extract from the file the NS records for the contained domain names.

A second script sends a request to _http://<domain>/.env for each of the known-valid domains and most-likely permutations of that domain for .env files, likely at the root dir/level of the domain.

Finally, hackers then used a valid API call to get information about the identity exposed in the .env file. The identity exposed had privileged IAM access but not full access that the hackers were able to use to create a new role with full-administrative rights over the entire


List 3 significant threats that were not misconfigurations

> [!]
> While not explicitly mentioned, I noticed that there was no mention of if the exfiltrated data was encrypted. 


> [!Poor IAM Controls/Account Hijacking]
> As the attackers were able to use the hijacked account to create a new account that effectively had root privileges, IAM controls should be reviewed to require an additional security mechanism (like MFA) for account creation with elevated privileges. Relying on certificates opens up the threat vector of forged or stolen certificates. 


> [!Possible lack of monitoring]
> Depending on if the AWS environment was configured as an extension of an organizations network, an active IDS might have detected the attackers bash script while it scanned for domains, a type of network activity that likely would not have been consistent with the baseline network profile. 

- How has the rise of ransomware as a service (RaaS) impacted the threat landscape for cloud computing? Provide a short explanation of its significance.

I think the rise of RaaS is increasingly causing conversations to happen about putting security as a higher priority in selecting cloud providers to avoid losing consumer/user confidence, or as a way to meet regulatory requirements