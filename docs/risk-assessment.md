# Hybrid Cloud Risk Assessment

Likelihood and impact are qualitative estimates for the simulated environment. Reassess them using actual asset criticality, exposure, threat intelligence, and control effectiveness.

| # | Threat scenario | Likelihood | Impact | Mitigation controls |
|---:|---|---|---|---|
| 1 | Phishing email delivers ransomware to an employee endpoint | High | High | Secure email gateway, SPF/DKIM/DMARC, attachment sandbox, URL analysis, EDR isolation, least privilege, immutable backups |
| 2 | Internet-facing web application is exploited to gain a foothold in the DMZ | Medium | High | DDoS protection, NGFW, WAF/API gateway, NIPS, patching, DMZ isolation, restricted DMZ-to-app rules |
| 3 | Stolen credentials enable unauthorized remote or cloud access | High | High | MFA, conditional access, privileged access management, least privilege, identity monitoring, short-lived credentials, SIEM correlation |
| 4 | Attacker moves laterally from a user endpoint to application or database systems | Medium | High | User/app/DB segmentation, default-deny stateful firewalls, EDR, internal NIDS, database access restricted to application tier |
| 5 | Misconfigured cloud security group or storage resource exposes sensitive data | Medium | High | Private subnets, narrow security groups, configuration monitoring, cloud audit logs, policy-as-code checks, exposure reviews |
| 6 | Compromised VPN account or appliance bridges on-premises and cloud trust zones | Medium | High | MFA, hardened and patched VPN gateway, certificate-based device identity, narrow VPN routes, NIDS monitoring, emergency revocation |
| 7 | Zero-day malware bypasses signature-based scanning | Medium | High | Behavioral EDR, sandbox detonation, application control, egress filtering, rapid isolation, threat hunting, tested recovery |
| 8 | Data exfiltration through unauthorized outbound channels | Medium | High | Egress allowlisting, DNS/proxy monitoring, DLP where appropriate, NIDS/EDR correlation, restricted data access, SIEM alerting |

## Risk treatment priorities
1. **Immediate:** enforce MFA for remote and privileged access; close direct public access to internal and database tiers.
2. **High priority:** deploy EDR and central logging; segment user, application, and database networks; secure email and public web ingress.
3. **Ongoing:** tune detections, review firewall and cloud policies, patch exposed assets, and exercise incident response.
4. **Assurance:** test backup restoration, cloud exposure detection, and segmentation controls at planned intervals.

A qualitative risk rating is not a substitute for a formal enterprise risk assessment. Record control owners, due dates, residual risk, and accepted exceptions during implementation.
