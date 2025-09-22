# 🛡️ Active Directory Testing Checklist

A compact, action-oriented checklist for pentesters, red teams, and security auditors to test Active Directory environments.

---

## 📌 1. Reconnaissance

* 🔍 **Active Directory Enumeration:** Nmap, BloodHound, ADInfo, ADExplorer

  * Enumerate domain controllers, users, groups, and permissions.
* 🌐 **DNS Enumeration:** DNSRecon, nslookup, dig

  * Enumerate DNS records to gather info about AD infrastructure.
* 🔎 **SPN Scanning:** SPNMap, BloodHound

  * Identify Service Principal Names (SPNs) associated with user accounts.

---

## 🔑 2. Authentication & Access

* 🔐 **Password Spraying:** SprayingToolkit, Hydra, Medusa

  * Attempt to authenticate with common passwords.
* 💣 **Brute-Force Attacks:** Burp Suite, Metasploit Framework, Ncrack

  * Systematically try all possible password combinations.
* 🗝️ **Kerberoasting:** GetUserSPNs, Rubeus, Impacket

  * Exploit Kerberos service tickets for offline cracking.
* 🔑 **Pass-the-Hash:** Mimikatz, Impacket, Metasploit Framework

  * Use NTLM hashes to authenticate and gain access.

---

## 📂 3. Privilege Escalation

* ⚡ **Group Policy Analysis:** Grouper2, BloodHound

  * Identify misconfigured or vulnerable GPOs.
* 🧩 **ACL Assessment:** BloodHound, Aclpwn, Nmap

  * Analyze permissions and access controls.
* 🏹 **Privilege Escalation:** BloodHound, PowerUp, BeRoot

  * Exploit misconfigurations to elevate privileges.
* 🔗 **Domain Trust Exploitation:** Powerview, BloodHound, Metasploit

  * Exploit trust relationships between domains.

---

## 🕵️ 4. Lateral Movement

* 🔄 **Lateral Movement Tools:** PowerShell Empire, Covenant, BloodHound

  * Move laterally within the network by compromising additional systems.
* 🛰️ **Rogue DHCP Server Detection:** DHCPloc, Wireshark

  * Identify unauthorized DHCP servers that can lead to MITM attacks.

---

## 🔒 5. Persistence

* 🛠️ **Domain Persistence Testing:** CrackMapExec, PowerShell Empire, Covenant

  * Test resilience against post-exploitation techniques.

---

## 🧹 6. Defense Evasion & Cleanup

* 🧹 Analyze replication logs: Replication Analyzer, Repadmin

  * Ensure integrity and consistency of AD replication.
* 📜 Clear logs responsibly (red team use)
* 🕳️ Detect AV/EDR bypass techniques

---

**References :**

* LinkedIn: [joas antonio](https://www.linkedin.com/in/joas-antonio-dos-santos)
