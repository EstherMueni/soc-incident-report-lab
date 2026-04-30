# SOC Incident Report: Brute Force and Privilege Escalation Detection

## 1. Overview
This report analyzes suspicious authentication activity observed on a Linux system. The activity includes multiple failed SSH login attempts followed by successful privilege escalation using sudo.

---

## 2. Incident Summary
- **Type:** Brute-force attack + Privilege escalation  
- **System:** Ubuntu Server  
- **Log Source:** /var/log/auth.log  
- **Detection Tool:** ELK Stack (Elasticsearch, Kibana, Filebeat)  

---

## 3. Timeline of Events

1. Multiple failed SSH login attempts detected
2. Repeated authentication failures from the same source
3. Successful login event observed
4. Subsequent sudo command execution

---

## 4. Evidence

### Failed Login Attempts
Kibana query:


### Sudo Activity
Kibana query:


---

## 5. Analysis

The repeated failed login attempts indicate a brute-force attack targeting SSH access.  
Following successful authentication, the use of sudo suggests privilege escalation.

This behavior aligns with common attack patterns:
- Initial access via credential guessing
- Escalation to higher privileges for system control

---

## 6. Impact Assessment

- Potential unauthorized access to the system  
- Risk of full system compromise  
- Possible data exposure or system manipulation  

---

## 7. Response Actions

- Monitor failed login thresholds  
- Implement account lockout policies  
- Restrict SSH access (e.g., disable password authentication)  
- Review user privileges and sudo access  

---

## 8. Lessons Learned

- Authentication logs provide critical visibility into attack patterns  
- Early detection of failed logins can prevent escalation  
- Continuous monitoring is essential for system security  

---

## 9. Conclusion

The activity observed represents a realistic attack scenario involving brute-force login attempts followed by privilege escalation. Proper monitoring and detection mechanisms are essential to identify and mitigate such threats.
