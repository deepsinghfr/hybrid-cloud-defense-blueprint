# Layered Defense Blueprint for Hybrid Cloud Networks

A practical, vendor-neutral security blueprint for a simulated enterprise operating on-premises infrastructure and a cloud VPC.

## Project structure
- `diagrams/hybrid-cloud-topology.drawio` — editable diagrams.net network topology.
- `docs/firewall-rules.md` — boundary policy, stateful inspection, and application filtering.
- `docs/ids-ips-strategy.md` — NIDS/NIPS/HIDS placement and justification.
- `docs/malware-defense.md` — endpoint, email, and sandbox controls.
- `docs/risk-assessment.md` — eight threat scenarios with likelihood, impact, and mitigation.
- `docs/incident-response.md` — SOC response workflow.

## Architecture overview
Internet traffic passes through DDoS protection and an edge next-generation firewall (NGFW). Public services terminate in a DMZ protected by a WAF and secure email gateway. A segmentation firewall controls access to separate user, application, database, and management subnets. An IPsec VPN or private circuit connects the on-premises network to a cloud VPC. Cloud ingress, private application, and private database subnets are isolated using security groups and network ACLs. NIDS/NIPS, HIDS/EDR, centralized logging, and a SIEM provide visibility across both environments.

**Core principles:** default deny, least privilege, segmentation, MFA, centralized visibility, encrypted transport, hardened endpoints, and tested recovery.

## Example addressing plan
All ranges are illustrative RFC 1918 addresses. Adapt them to the real enterprise address plan and check for overlap before deployment.

| Zone | Example CIDR | Purpose |
|---|---|---|
| On-prem DMZ | 10.10.10.0/24 | Reverse proxy, WAF, public API gateway, mail relay |
| User subnet | 10.10.20.0/24 | Managed employee endpoints |
| Application subnet | 10.10.30.0/24 | Internal application services |
| Database subnet | 10.10.40.0/24 | Restricted data stores |
| Management subnet | 10.10.50.0/24 | Bastion, administration, monitoring |
| Cloud VPC | 10.20.0.0/16 | Cloud network boundary |
| Cloud ingress | 10.20.1.0/24 | Load balancer / ingress gateway only |
| Cloud private app | 10.20.2.0/24 | Private application workloads |
| Cloud private DB | 10.20.3.0/24 | Private managed database / data tier |

No database, management interface, or ordinary application workload should receive direct public internet exposure.

## Topology
Open the editable `diagrams/hybrid-cloud-topology.drawio` file with [diagrams.net](https://app.diagrams.net/). It shows the DMZ, internal subnets, cloud VPC, boundary controls, VPN, sensors, and centralized SIEM.

## Implementation sequence
1. Confirm business data flows, asset owners, and non-overlapping CIDR ranges.
2. Build network zones and routing boundaries before migrating workloads.
3. Apply default-deny firewall policies and test each permitted flow.
4. Configure cloud security groups, network ACLs, private endpoints, and centralized identity.
5. Deploy NIDS/NIPS at network choke points and HIDS/EDR to managed hosts.
6. Integrate firewall, endpoint, identity, email, VPN, and cloud audit logs into the SIEM.
7. Enable secure email controls, endpoint hardening, application control, and sandbox detonation.
8. Run vulnerability scans, segmentation tests, tabletop exercises, and recovery tests.
9. Review rules and detections regularly; remove obsolete access.

## Validation checklist
- [ ] Public users can reach only approved DMZ ingress services.
- [ ] DMZ hosts cannot initiate arbitrary connections to user or database networks.
- [ ] Application tiers can reach only required database ports and destinations.
- [ ] Management access requires an approved path, MFA, and privileged identity.
- [ ] Cloud database tier has no public route or public IP.
- [ ] VPN permits only explicitly approved on-premises/cloud flows.
- [ ] NIDS/NIPS and HIDS/EDR alerts reach the SIEM.
- [ ] Email attachments and suspicious URLs are inspected; unknown files are detonated in isolation.
- [ ] Backups are isolated/immutable and restoration is tested.

## Scope and assumptions
This is a simulated enterprise design, not a production-ready configuration. Product syntax, cloud-provider controls, regulatory obligations, traffic volumes, and business requirements must be validated before deployment. TLS inspection should be implemented only where lawful, proportionate, and supported by privacy policy; sensitive categories may require bypass or alternative inspection.
