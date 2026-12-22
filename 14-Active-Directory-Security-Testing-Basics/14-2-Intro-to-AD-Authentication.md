# Jr. Pen. 14.2. Intro to AD Authentication

### Task 1 - Introduction

In this room, we will explore how authentication functions within AD environments. You will learn about the two primary authentication protocols used in Windows domains, namely NTLM and Kerberos, and gain hands-on experience identifying which protocol is being used during a live session. This foundational knowledge is essential before moving on to more advanced topics, such as credential harvesting, relay attacks, and ticket-based exploitation, covered in later rooms.

### Task 2 - Authentication in AD

In Active Directory, **authentication** verifies who you are, using material like passwords, certificates, or hashes, before **authorisation** decides what resources you can access. Identity verification relies primarily on **NTLM** (a legacy challenge-response protocol) and **Kerberos** (the modern ticket-based default), while protocols like LDAP, WebDAV, and SMB ride on top of them and certificate logins still issue Kerberos tickets for session access; because most AD attacks exploit flaws in NTLM or Kerberos, understanding both is crucial.  

Answer the questions below

> What is the process called that proves your identity?
> 

Authentication

> What is the process called that determines what you are allowed to access?
> 

Authorisation

### Task 3 - NetNTLM Authentication

NTLM (NetNTLM) is a legacy challenge-response authentication protocol (available in NTLMv1 and stronger NTLMv2) where a client proves knowledge of its password's NT hash to a target service, which then verifies the response with the domain controller, without sending the password in cleartext. Although largely superseded by Kerberos in modern Active Directory, NTLM persists due to its simplicity, lack of clock-sync requirements, workgroup support, and fallback use (such as connecting via IP address, lacking an SPN, or reaching non-domain/legacy systems), but it introduces major security risks including no mutual authentication, weak cryptography, relay attacks, pass-the-hash, and extra DC overhead, as seen when tools like Impacket's `smbclient.py` authenticate to SMB shares over NTLM.

**Answer the questions below**

> In NetNTLM, does the client authenticate directly to the domain controller or to the service they want to access?
> 

Service

> What is the name of the random value that the server sends to the client during NetNTLM authentication?
> 

Challenge

> What is the value of Flag 1 that you can recover from SHARE1?
> 

THM{5cbcc61a-3178-4220-88b4-367c1bbb48e7}

### Task 4 - Kerberos Authentication

Kerberos is the default ticket-based Active Directory authentication protocol where clients authenticate first to the domain controller's KDC (AS and TGS) to get a **TGT** (encrypted with the **KRBTGT** hash) and then **Service Tickets** for target **SPNs** across a five-step flow (**AS-REQ**, **AS-REP**, **TGS-REQ**, **TGS-REP**, **AP-REQ**). It avoids sending passwords/hashes over the wire, supports mutual authentication and SSO, and validates service tickets locally, but requires clock sync within 5 minutes and opens doors to Kerberoasting, ticket attacks, and stolen Linux **ccache** ticket files (`/tmp/krb5cc_%{uid}`).

Answer the questions below

> What is the name of the ticket issued by the KDC that allows you to request service tickets?
> 

Ticket Granting Ticket

> What special account's password hash is used to encrypt all TGTs?
> 

krbtgt

> What environment variable is used to specify the location of a Kerberos credential cache file on Linux?
> 

KRB5CCNAME

> What is the value of Flag 2 that you can recover from SHARE2 using Kerberos authentication?
> 

THM{0d3f818a-427a-425c-a451-55e43b83e876}

### Task 5 - Weaknesses in AD Authentication

Active Directory authentication weaknesses stem from NTLM flaws, unsalted MD4 hashes, lack of mutual authentication, and direct hash/challenge-response abuse enabling Pass-the-Hash, NTLM relay, downgrade attacks, and interception, Kerberos abuses including Kerberoasting, AS-REP Roasting, Pass-the-Ticket, Overpass-the-Hash, and forged Golden or Silver Tickets, and configuration issues like weak or stale passwords, password spraying, and misconfigured delegation, with hands-on labs previewing SMB share access via cracked weak password hashes, Pass-the-Hash, Kerberoasting, and Golden Ticket forgery.

**Answer the questions below**

> What is the value of Flag 3 that you can recover from SHARE3 by cracking the hash?
> 

THM{0eef8df3-c8ea-41ad-acd7-ae0479b2badf}

> What is the value of Flag 4 that you can recover from SHARE4 by performing a Pass-the-Hash attack?
> 

THM{284c6735-b7c1-4221-b072-abf30a54eeda}

> What is the value of Flag 5 that you can recover from SHARE5 by authenticating using the credentials recovered through the Kerberoast attack?
> 

THM{5b57e69d-7089-4282-ba04-c72de9bfdb38}

> What is the value of Flag 6 that you can recover from SHARE6 by creating a Golden Ticket?
> 

THM{eac75729-86ea-4bab-98de-1c5ce3552f67}

### Task 6 - Detections & Mitigations

**Key Windows Event IDs**

| **Event ID** | **Log** | **Description** |
| --- | --- | --- |
| 4624 | Security | Successful logon: check Authentication Package and Logon Type |
| 4625 | Security | Failed logon, useful for detecting password spraying |
| 4768 | Security | Kerberos TGT requested |
| 4769 | Security | Kerberos service ticket requested; key for Kerberoasting detection |
| 4771 | Security | Kerberos pre-authentication failed; useful for detecting AS-REP Roasting and brute force |

**Mitigations**

| **Attack** | **Mitigation** |
| --- | --- |
| Pass-the-Hash | Add privileged accounts to the Protected Users group; disable NTLM where Kerberos is available |
| NTLM Relay | Enforce SMB signing; enable Extended Protection for Authentication (EPA) on LDAP and AD CS |
| Kerberoasting | Use strong, random passwords for service accounts or migrate to Group Managed Service Accounts (gMSA) |
| Golden Ticket | Protect the KRBTGT account; reset its password twice after any suspected compromise |
| Password Spray | Configure account lockout policies; monitor Event ID 4625 for repeated failures across accounts |

**Answer the questions below**

> Which Event ID is logged when a Kerberos TGT is requested?
> 

4768

> In a Pass-the-Hash attack detected via Event ID 4624, what value appears in the Authentication Package field?
> 

NTLM

### Task 7 - Conclusion

In this room, you have learned about authentication in AD environments. To summarise, we covered:

- The difference between authentication and authorisation in AD
- How NTLM and Kerberos authentication protocols work at a high level
- The inherent weaknesses in both protocols that make them vulnerable to attack
- Practical exploitation of weak password hashing, Pass-the-Hash, Kerberoasting, and Golden Ticket attacks
- Key Windows Event IDs for detecting authentication attacks and mitigations for each technique
