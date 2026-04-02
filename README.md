# GCP Security Monitoring & Incident Detection Lab

## Project Overview
This project demonstrates the ability to monitor administrative activity in Google Cloud Platform (GCP) using audit logs. The objective is to detect unusual or risky actions, analyze security implications, and propose mitigation strategies. It highlights skills in security operations, IAM monitoring, and incident reporting.

---

## Scenario
Administrative actions were performed in a GCP project, including creating, stopping, and deleting a VM instance, as well as using service account privileges (`iam.serviceAccounts.actAs`). The goal is to detect potentially risky activity and evaluate access control implications.

---

## Observations
- Multiple VM lifecycle actions detected (`compute.instances.insert`, `stop`, `delete`)  
- Service account impersonation observed via `iam.serviceAccounts.actAs` event  
- Repeated administrative actions performed within a short time window  

---

## Analysis
- **Actor:** `antoninahakeelah101@gmail.com`  
- **Actions Detected:**
  - Created VM instance `justtestvm`
  - Stopped and deleted VM multiple times
  - Used service account privileges (`actAs`) to perform actions  

**Security Insight:**  
- `iam.serviceAccounts.actAs` allows impersonation of a service account to perform actions with its privileges. Misuse can lead to **privilege escalation** or unauthorized resource access.  
- Repeated VM stop/delete actions can indicate misconfiguration, testing activity, or potentially risky administrative behavior.  

---

## Risk Impact
- Potential privilege escalation through service account misuse  
- Unintended changes to critical resources  
- Lack of proper monitoring could allow unauthorized actions to go undetected  

---

## Response & Recommendations
- Enforce least privilege for service accounts  
- Monitor `actAs` activity and set alerts for suspicious patterns  
- Implement review procedures for repeated administrative actions  
- Conduct regular audits of IAM roles and permissions  

---

## Outcome
- Strengthened ability to detect risky administrative actions  
- Improved visibility into IAM activity and system changes  
- Demonstrated hands-on skills in security monitoring and incident reporting  

---

## Skills Demonstrated
- GCP audit log monitoring  
- IAM and service account risk analysis  
- Security operations and incident detection  
- Log interpretation and risk documentation  
- Security reporting and remediation recommendations  

---

## Optional Enhancements
- Include screenshots of Logs Explorer highlighting suspicious events  
- Add links to scripts or queries used for log filtering  
- Expand with additional simulated incidents for more depth  