# Raspberry Pi 5 Home SOC Lab
Hands-on Security Operations Lab I built on a Raspberry Pi 5. Runs real detection and monitoring tools, every finding and incident is documented. The goal; a working home SOC. DNS filter, default-deny firewall, intrusion detection, and SIEM that can be operated and investigated.
Investigations under docs/investigations/ are my highlights of this project. Displaying that I can operate, trouble and make tuning decisions. 
# Architecture
[Internet] ── [ISP Gateway 10.0.0.1] ── LAN 10.0.0.0/24
                                          ├── Raspberry Pi 5 "Cris-pi" (10.0.0.169)
                                          │     ├── Pi-hole (Docker) — DNS filtering :53, web :8080
                                          │     ├── nftables — default-deny host firewall
                                          │     ├── Suricata — intrusion detection (IDS)
                                          │     └── Loki + Promtail + Grafana — SIEM / dashboards
                                          ├── MacBook Pro (admin workstation / scan source)
                                          └── Other LAN clients
# How Detection Flows
Network traffic → Suricata → eve.json → Promtail → Loki → Grafana
A suspicous packet or scan hits the wire, then Suricata matches it against a rule, writes the alert to eve.json, and it flows through the pipeline until it shows up on Grafana dashboard. Building that chain end to end and proving it works on the monitoring side.
