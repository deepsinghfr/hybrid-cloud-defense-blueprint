# Incident Response Workflow

## Trigger examples
- EDR reports ransomware behavior or credential theft.
- NIDS/NIPS detects exploitation or command-and-control traffic.
- Sandbox verdict identifies a malicious attachment.
- SIEM correlates anomalous identity activity with unusual cloud API calls.
- Cloud posture monitoring detects public exposure or disabled audit logging.

## Response phases
1. **Prepare:** maintain contact lists, asset inventory, logging, clean recovery media, tested backups, and approved isolation playbooks.
2. **Detect and triage:** validate alert confidence; identify affected user, host, workload, account, data, and trust boundary; assign severity and incident owner.
3. **Contain:** isolate confirmed infected endpoints with EDR; block malicious indicators at DNS/proxy/firewall; disable or revoke compromised credentials and tokens; restrict affected VPN or cloud identities. Preserve critical services where safe.
4. **Investigate:** preserve endpoint, firewall, VPN, identity, email, and cloud audit logs; determine initial access, persistence, lateral movement, and potential data exposure.
5. **Eradicate:** remove malware and persistence, patch exploited vulnerabilities, rotate secrets, rebuild compromised systems from trusted images, and remove unauthorized access.
6. **Recover:** restore verified clean data, validate security controls, monitor for recurring indicators, and return systems to service in stages.
7. **Learn:** conduct a post-incident review, update detections and firewall policy, document lessons, and track corrective actions to closure.

## Example SOC correlation
A suspicious email attachment is detonated by the sandbox. The email gateway quarantines the message. If a user executed a related file, EDR isolates the endpoint and reports process/network telemetry. The SIEM correlates the endpoint event with DNS, proxy, firewall, and identity logs. Analysts revoke exposed credentials, search for the same indicators across the fleet, and restore the endpoint from a trusted image if required.

## Governance
Define severity levels, notification obligations, evidence handling, legal/privacy escalation, recovery objectives, and decision authority before an incident. Automated containment must be tested and have a documented rollback path.
