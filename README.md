# 🛡️ Dcdiag

**Active Directory Domain Controller Diagnostics**

A clean and practical guide to checking the health of Windows Server domain controllers.

---

### 📌 About

Dcdiag is a built-in Windows Server tool that helps administrators quickly evaluate the condition of Active Directory domain controllers.  
It focuses on discovering problems that affect authentication, replication, DNS, Group Policy, and overall domain stability.

This project provides structured documentation to help you:

- Understand what Dcdiag actually checks  
- Interpret the most important test results  
- Recognize common Active Directory failure patterns  
- Follow a logical troubleshooting order  

---

### 🔍 What Dcdiag Helps You Detect

| Component                  | Common Problems                              |
|---------------------------|----------------------------------------------|
| 🌐 Connectivity           | Domain controller unreachable or isolated    |
| 📡 DNS                    | Incorrect records, resolution failures       |
| 🔄 Replication            | Data inconsistency between domain controllers|
| 📁 SYSVOL / NETLOGON      | Group Policy and logon issues                |
| 🔐 Kerberos               | Authentication failures                      |
| ⏱️ Time Synchronization   | Ticket validation and trust problems         |
| ⚙️ Services               | Critical Windows services not running        |

---

### ⚠️ Why Regular Checks Matter

Even small configuration mistakes can create serious problems:

- Users unable to log in  
- Computers failing to join the domain  
- Group Policies not applying  
- Slow or failed authentication  
- Replication delays between sites  
- Inconsistent user and group data  

Running Dcdiag regularly helps catch these issues before they affect a large number of users.

---

### 🧭 Recommended Diagnostic Flow

1. **Check basic connectivity**  
   Make sure the domain controller is reachable.

2. **Verify DNS health**  
   Incorrect DNS is one of the most common root causes.

3. **Review replication status**  
   Look for failures or delays between domain controllers.

4. **Inspect SYSVOL and NETLOGON**  
   These are critical for Group Policy and logons.

5. **Check Kerberos and time synchronization**  
   Time drift frequently breaks authentication.

---

### 🛠️ Typical Situations to Use Dcdiag

- After promoting a new domain controller  
- When users report login problems  
- After network or firewall changes  
- During migration or server replacement  
- When Group Policies stop applying  
- As part of routine Active Directory maintenance  
- When investigating issues in remote sites  

---

### ✅ Strengths of Dcdiag

- Built into Windows Server  
- No additional software required  
- Works both locally and remotely  
- Covers multiple critical areas at once  
- Useful for both quick checks and deeper investigation  
- Suitable for small and large environments  

---

### ❗ Important Limitations

Dcdiag is a diagnostic tool, not a full monitoring or repair system.  
You should always combine its results with:

- Event Viewer logs  
- DNS configuration review  
- Replication status (`repadmin`)  
- Firewall and network settings  
- System time verification  

---

### 💡 Best Practices

- Run health checks on a regular schedule  
- Keep accurate time synchronization across the domain  
- Avoid pointing domain controllers to public DNS servers  
- Document infrastructure changes  
- Investigate repeated warnings instead of ignoring them  
- Maintain good backups of domain controllers  

---

### 👥 Who This Guide Is For

- System administrators  
- Active Directory specialists  
- Infrastructure engineers  
- IT support teams  
- Anyone learning Windows Server administration  

---

### 📝 Final Note

Dcdiag remains one of the most effective first steps when diagnosing Active Directory problems.  
Used correctly, it helps you quickly identify the real source of issues and keep your domain environment stable and reliable.
