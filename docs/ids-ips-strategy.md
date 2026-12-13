# IDS/IPS Deployment Strategy

## Sensor selection
Use a **hybrid deployment**: network-based sensors provide traffic visibility and host-based sensors provide workload activity. Neither is sufficient alone.

| Sensor | Placement | Mode | Justification |
|---|---|---|---|
| NIDS | Internet edge, DMZ-to-internal boundary, selected internal aggregation links | Passive via TAP/SPAN | Detects scans, exploit attempts, command-and-control patterns, and lateral movement without becoming a traffic bottleneck |
| NIPS | Inline at internet-facing and high-risk north-south choke points | Inline prevention | Blocks high-confidence malicious traffic before it reaches exposed services; tune carefully to avoid false-positive outages |
| Cloud NIDS | Cloud traffic mirror / virtual network sensor plus provider-native threat detection | Passive / managed | Provides visibility into VPC traffic that may not traverse the on-prem perimeter |
| HIDS / EDR | Employee endpoints, DMZ servers, application servers, database hosts, and cloud workloads | Host agent | Detects process execution, file changes, persistence, privilege escalation, and activity inside encrypted sessions |
| File / email sandbox | Secure email gateway and web download workflow | Isolated detonation | Analyzes suspicious attachments, URLs, and unknown files before delivery or execution |

## Detection coverage
- **North-south:** Internet-to-DMZ, DMZ-to-internal, on-prem-to-cloud, and cloud ingress/egress.
- **East-west:** user-to-app, app-to-database, and workload-to-workload flows.
- **Host:** suspicious child processes, script abuse, persistence, privilege escalation, and security-tool tampering.
- **Identity:** anomalous sign-ins, MFA fatigue, privilege escalation, and service-account misuse.
- **Cloud control plane:** public storage exposure, security-group changes, new privileged identities, disabled logging, and unusual API calls.

## Alert handling and tuning
1. Forward sensor events to a central SIEM with asset, owner, zone, identity, and severity context.
2. Correlate NIDS alerts with EDR telemetry, firewall flows, DNS, identity logs, VPN events, and cloud audit trails.
3. Use threat intelligence as enrichment, not as the sole basis for blocking.
4. Block automatically only for high-confidence detections with tested rollback. Route uncertain alerts to analyst triage.
5. Baseline normal traffic and tune signatures to reduce false positives.
6. Test detection using authorized simulations and controlled validation exercises.

## Placement rationale
A passive NIDS at the DMZ/internal boundary sees attempts to cross the key trust boundary. An inline NIPS at the internet edge can stop known high-confidence attacks. Host-based EDR is essential because network sensors may not inspect encrypted payloads and cannot reliably observe local process behavior. Cloud traffic mirroring and provider-native detections close visibility gaps when traffic stays inside a VPC.

## Availability and privacy
Deploy sensors redundantly where continuity requires it. Monitor sensor health and packet loss. Use encrypted log transport, restricted SIEM access, retention limits, and privacy controls. Do not assume passive sensors can see payloads protected by end-to-end encryption.
