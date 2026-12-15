# Top Hacker Shows Us How It is Done 
## Part 1
1. Hacking hotel TVs: hotel TVs connected to networks can be manipulated remotely, potentially allowing hackers to control what guests watch or monitor their activity 
2. Hacking Wi-Fi networks: devices designed to detect wireless networks and capture passwords, even from a distance 
3. Bluetooth surveillance: bluetooth signals from phones and laptops can reveal information about people's movements and activities 
4. Breaking encryption: hackers test security systems by sending unexpected information and looking for weaknesses in their protocols  
5. Hacker think differenctly: hackers are curious people who enjoy discovering how things work, finding weaknesses, and exploring possibilities that other might overlook 

## Part 2
### AI Agent Attacks: Prompt Injection & Unauthorized Tool Access

1. What is the vulnerability being exploited? 
The vulnerability is called indirect prompt injection. It happens when an attacker hides malicious instructions inside content that an AI agent is expected to read, such as a website, email, PDF, or documents. The AI may mistake these instructions for legitimate commands and follow them isntead of its original task 

2. What information, data, or control can be gained by a hacker exploiting this vulnerability?
A hacker could potentially gain access to private information, including personal emails, confidential documents, passwords or business data that the AI agent is authorized to access. They could also manipulate the AI into sending unauthorized emails, sharing sensitive files, or performing actions on behalf of the user without their knowledge 

3. How is the hack performed?
The attacker creates a webpage, email, or document containing hidden instructions designed to manipulate an AI agent. When the user asks the AI to read or summarize that content, the AI processes the malicious instructions along with the legitimate information. If the AI follows those instructions and has access to connected tools, the attacker may be able to make it perform unauthorized actions or expose private information. The attack is particularly dangerous because the user might not even notice that anything suspicious happened 

4. Mitigation?
- Limit permissions: AI agents should only have access to the information and tools they actually need 
- Human approval: Require users to approve sensitive actions, such as sending emails, deleting files, or sharing private information 
- Separate Instructions from data: AI systems should be designed to recognize that external content is untrusted and should not automatically follow instructions found inside it 
- Security testing: Companies should regularly test their AI agents against prompt injection attacks 
- Monitor AI activity: Suspicious actions and unusual data transfers should be detected and blocked 

# Case Studies 
## Microsoft Midnight Blizzard Attack 

1. Who where the victims of the attacks?
The victims were Microsoft and some of its employees, including members of the senior leadership team and employees working in cybersecurity, legal, and other departments. The attackers accessed a small number of corporate email accounts and stole emails and attached documents. 

2. What technologies and tools were used in the attack?
The attackers used a password-spraying technique to gain access to a Microsoft test account. They also abused OAuth applications, which are used to authorize applicaitons to access servics and data. Additionally, they used residential proxy networks to hide the origin of their connections and make detection more difficult.

3. When did the attack happen within the network?
The attack began in late November 2023, when the attackers compromised a legacy test account. Microsoft detected the attack on January 12, 2024, and publicly announced it on January 19, 2024.

4. What systems were targeted?
The attackers initially targeted a legacy Microsoft test environment. They then gained access to Microsoft's corporate email environment, particularly Exchange Online. Later, they also attempted to access internal systems and source code repositories 

5. What was the motivation of the attackers in this case? What did they hope to achieve?
The attackers were identified as Midnight Blizzard, a Russian state-sponsored hacking group. Their main motiviation was cyber espionage. They wanted to collect sensitive information from Microsoft's employees, particularly information related to their own activities and operations 

6. What was the outcome of the attack? 
The attackers successfully accessed some corporate email accounts and stole emails and attached documents. Microsoft investigated the incident, removed the attackers' access, and strengthened its security systems. In March 2024, Microsoft also reported attempts by the attackers to use stolen information to access internal systems and source code repositories 

# Details of Attacks 
## IoT vulnerabilities 
1. Industry: Industrial Control Systems (ICS)
Outdated software, weak passwords, and default credentails can allow attackers to access industrial control systems and potentially disrupt factory operations 

2. Energy Systems: Smart Inverters 
Vulnerabilities in internet-connected solar inverters could allow attackers to manipulate settings or interfere with electricity generation and grid stability 

3. Healthcare: Contec CMS8000 Patient Monitor (2025)
CISA discovered a hidden backend in the monitor's firmware that could expose patient information and potentially allow unauthorized remote access and device modification 

4. Government: Internet-connected Surveillance Cameras
Vulnerabilities in IP cameras can allow unauthorized access, surveillance, sensitive data leaks, or remote control of camera systems 


## Analysis of an IoT vulnerability 

Contec CMS8000 Patient Monitor: 2025 

1. What is the vulnerability?  
The vulnerability is a hidden backdoor discovered in the firmware of the Contec CMS8000 patient monitor in January 2025

The device contains hidden functionality that can bypass normal security controls and communicate with a hard-coded external IP address. It also has a weakness that can expose patient information without proper authorization 

CISA identified two vulnerabilities
- CVE-2025-0626: hidden functionality that could potentially allow remote access and modification of the device 

- CVE-2025-0683: exposure of private patient information to unauthorized parties

2. Who might exploit it?
Cybercriminals, malicious hackers, or groups involved in cyber espionage could exploit this vulnerability 
Cybercriminals might target hospitals to steal confidential patient records or disrupt medical services. Espionage groups might use the vulnerability to collect sensitive medical information 

3. Why does the vulnerability exist? 
The vulnerability exists because the device's firmware contains hidden functionality and insecure communication mechanisms.
The monitor communicates with a hard-coded external IP address, bypassing normal network settings. It can also transmit patient information without proper encryption 

4. What could be done to limit the vulnerability? 
- Update firmware: manufacturers should release security updates to remove the backdoor and fix vulnerabilities  
- Network isolation: hospitals should separate medical devices from public networks and other less-secure systems  
- Encrypt communication: patient information should be encrypted when transmitted over networks  
- Monitor network traffic: hospitals should monitor unusual connections and unauthorized communications  
- Restrict access: only authorized medical staff and systems should be able to access or modify medical devices 
- Security testing: manfacturers should regularly test their devices for vulnerabilities before releasing them   


# Black Hats Visualization 

## Scenario #01: AI powered phishing attack 

1. Who is the attacker?
A cybercriminal who uses AI to create convincing phishing messages and impersonate company employees 

2. What organization or group is the attacker associated with, if any?
The attacker belongs to a fictional cybercriminal group called AI phantom  

3. What is the motive of the attacker?
The main motivation is financial gain. The attacker wants to steal employee login credentials and gain access to company financial accounts 

4. What method of attack was used?
The attacker uses AI-generated phishing emails and deepfake voice messages to impersonate a company's CEO or financial manager and convince employees to reveal sensitive information or approve fraudulent payments 

5. What was the target and vulnerability used against the business?
The target is the company's finance department. The vulnerability is human trust and insufficient identity verification, combined with weak authentication systems

6. How could this attack be prevented or mitigated? 
- Provide cybersecurity awareness training 
- Use multi-factor authentication (MFA)
- Verify usual payment requests through a separate communication channel 
- Use email security systems to detect suspicious messages 
- Require multiple approvals for large financial transactions

## Scenario #02: Ransomware attack against a hospital 

1. Who is the attacker?
A group of cybercriminals specializing in ransomware attacks

2. What organization or group is the attacker associated with, if any?
The attackers belong to a fictional ransomware group called BlackLock 

3. What is the motive of the attacker?
Their main motivation is financial gain. They want to force the hospital to pay money by threatening to publish stolen patient records and disrupt hospital operations 

4. What method of attack was used?
The attackers use a phishing email containing a malicious attachment. After an employee opens it, malware enters the hospital network and spreads to connected systems, encrypting important files 

5. What was the target and vulnerability used against the business?
The target is the hospital's computer network, including patient databases and administrative systems. The vulnerabilities include outdated software, weak passwords, and insufficent network security 

6. How could this attack be prevented or mitigated? 
- Regularly update OS and software 
- Use endpoint protection and antivirus software 
- Train employees to recognize phishing emails 
- Keep offine and regularly tested backups 
- Separate critical medical systems from ordinary office networks 
- Use MFA for remote access 

## Scenario #03: State-sponsored cloud espionage attack 

1. Who is the attacker?
A highly skilled hacker working for a foreign government 

2. What organization or group is the attacker associated with, if any?
The attacker is associated with a fictional state-sponsored hacking group called Shadow Falcon 

3. What is the motive of the attacker?
The main motivation is espionage. The attacker wants to steal conditional business information, research intellectual property, and future technology plans to benefit their government 

4. What method of attack was used?
The attacker exploits stolen employee credential and weaknesses in cloud identity management. They use unauthorized access to enter the company's cloud environment and collect confidential files without immedicately disrupting normal operations 

5. What was the target and vulnerability used against the business?
The target is a technology company's cloud infrastructure, including databases, internal documents, and intellectual property. The vulnerabilities include weak access controls, stolen credentials, excessive user permissions, and insufficient monitoring of cloud activity  

6. How could this attack be prevented or mitigated? 
- Enforce MFA and strong authentication 
- Apply the principle of least privilege 
- Monitor cloud accounts for unusual activity 
- Encrypt sensitive company information 
- Regularly audit user permissions 
- Use security alerts to detect suspicious logins and data transfer 