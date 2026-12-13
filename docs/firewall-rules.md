# Firewall Policy and Boundary Rules

## Policy baseline
- **Default deny:** deny and log traffic not explicitly permitted.
- **Stateful inspection:** permit established/related return traffic automatically; do not create broad reverse-direction rules.
- **Application awareness:** identify applications and protocols rather than trusting port numbers alone. Use WAF/API gateway controls for HTTP/S.
- **Least privilege:** specify source zone, destination, service, and business owner.
- **Egress control:** restrict outbound destinations and protocols; route web access through an authenticated secure web gateway/proxy.
- **Rule hygiene:** attach owner, purpose, ticket, and review/expiry date to every exception.
- **Logging:** log denies and security-relevant allows; forward events to the SIEM.

## Boundary policy matrix

| Boundary | Permit (illustrative) | Deny / control | Inspection |
|---|---|---|---|
| Internet → edge / DMZ | TCP 443 to public WAF/reverse proxy; TCP 25 only to designated mail gateway if inbound mail is hosted | All other inbound traffic; no direct access to internal or cloud private ranges | Stateful NGFW, DDoS protection, reputation feeds, IPS, WAF |
| DMZ → internal app | Only required proxy-to-app flows, e.g. TCP 8443 to named application services | DMZ-to-user, DMZ-to-database, and arbitrary east-west access | Stateful segmentation firewall; protocol/application validation |
| User → internal app | Approved business applications over TLS, e.g. TCP 443 | Direct user-to-database; SMB/RDP/SSH between ordinary endpoints unless explicitly managed | Identity-aware NGFW, DNS/web filtering, NIDS |
| App → database | Only application hosts to database listener, e.g. TCP 5432 for PostgreSQL or TCP 3306 for MySQL (select only the actual platform) | User, DMZ, and internet access to database tier | Stateful firewall; database activity monitoring |
| Management → workloads | Bastion/jump-host to approved admin ports (SSH 22, RDP 3389, or platform-specific ports) | Direct administration from user VLAN or public internet | MFA, privileged access management, session logging, HIDS/EDR |
| On-prem → cloud over VPN | Explicit app-to-app and admin-to-management flows required by documented workloads | Any-any routing; cloud DB access from broad on-prem ranges | IPsec encryption, route filtering, stateful NGFW, NIDS |
| Cloud ingress → private app | Load balancer/ingress gateway to selected app targets on required ports | Public subnet directly to cloud DB; public SSH/RDP | Cloud security groups, WAF, cloud-native threat detection |
| Cloud app → cloud DB | Only app security-group identity to DB security-group identity on database listener | Internet, ingress subnet, and unrelated workloads | Stateful security groups; database audit logs |
| Workload → internet (egress) | Approved DNS resolver, NTP, OS update repositories, and HTTPS via proxy/NAT gateway | Direct outbound SMTP, unknown DNS, anonymizers, unapproved destinations | DNS security, TLS-aware proxy where appropriate, egress NGFW |

Port examples are illustrative. Replace them with actual application protocols and ports. Do not enable both database examples unless both engines are genuinely used.

## Stateful inspection and application-layer filtering
A stateful firewall tracks connection state and allows response packets for permitted sessions. This reduces the need for broad reverse-direction rules but does not replace explicit authorization for new connections.

Application-layer controls include WAF rules for common web attacks, request-size limits, bot/rate controls, API authentication and schema validation, DNS filtering, secure web gateway policy, and protocol validation. TLS inspection should be used only where legally permitted and operationally appropriate; define privacy-sensitive bypasses and protect inspection keys.

## Operational controls
1. Review high-risk rules monthly and all rules at least quarterly.
2. Remove temporary rules at expiry; use time-bound approvals.
3. Alert on repeated denies, policy changes, new public exposure, and unexpected east-west traffic.
4. Test rules from both sides of every trust boundary after changes.
5. Keep cloud security groups narrow. Network ACLs are generally stateless, so explicitly account for return traffic when using them.
