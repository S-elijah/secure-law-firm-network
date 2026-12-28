# Secure Law Firm Network

![Secure law firm network topology](secure-law-firm-network/diagrams/NETWORK%20TOPOLGY%20DESIGN%20.png)

A Cisco Packet Tracer learning lab for a small law-firm network. Its central design goal is to place reception/guest devices, lawyers and the case-file server in separate VLANs. This is a simulation, not a deployed firm network or a production security assessment.

## Project goals

- Practise VLAN segmentation and 802.1Q trunking.
- Route between VLANs using router-on-a-stick and provide addresses with DHCP.
- Apply basic device access hardening and document what remains to be secured.
- Test the Packet Tracer design rather than infer security from reachability alone.

## Architecture and addressing

The current design uses three VLANs and three `/24` subnets:

| VLAN | Purpose | Subnet |
|---:|---|---|
| 10 | Reception and guest | `192.168.10.0/24` |
| 20 | Lawyers | `192.168.20.0/24` |
| 30 | Servers / case-files database | `192.168.30.0/24` |

The project README describes three access switches, 802.1Q trunks, router-on-a-stick subinterfaces (`Gi0/0.10`, `.20`, `.30`) and DHCP for each VLAN. It reports that PC1 received `192.168.10.22` by DHCP. Device hardening described includes an enable secret, console/VTY passwords, password encryption and a login banner. These are lab configurations; no real case-file database or data should be used.

## What works and what is still planned

The existing project notes report the DHCP address above and identify screenshots for VLAN configuration, trunks/subinterfaces and host addressing. They do not establish that access to VLAN 30 is restricted. The following items are explicitly listed as **Phase 2 / planned**, not completed: an ACL allowing only lawyers to reach VLAN 30, a Linux edge firewall, SSH instead of Telnet, and a Python failed-access alert script. Until the ACL and its allowed/denied paths are tested, do not describe the case-file server as protected from reception or guest traffic.

## Getting started

1. Install Cisco Packet Tracer.
2. Open [`secure-law-firm-network/Network design.pkt`](https://github.com/S-elijah/secure-law-firm-network/blob/main/secure-law-firm-network/Network%20design.pkt).
3. Inspect VLAN membership, trunk configuration, router subinterfaces, DHCP pools and the saved device configurations before making changes.
4. Work on a copy. Re-run DHCP, inter-VLAN connectivity and both permitted and denied access tests after any change; save and reopen the project to check persistence.

## Tests and screenshots

Existing screenshot and diagram assets are in [`secure-law-firm-network/Screenshots`](https://github.com/S-elijah/secure-law-firm-network/tree/main/secure-law-firm-network/Screenshots) and [`secure-law-firm-network/diagrams`](https://github.com/S-elijah/secure-law-firm-network/tree/main/secure-law-firm-network/diagrams). Filenames include DHCP router configuration, PC addressing, subinterface status, VLAN configuration, password/access configuration, a data-flow diagram, topology diagram and use-case diagram. The saved filenames are evidence files, not a fresh test run; inspect the images and confirm their contents before relying on a particular result. No ACL-denial result is documented here.

## Security and publishing precautions

- Several existing screenshot filenames indicate password/access configuration. Review and redact every screenshot and the `.pkt` configuration before sharing; this README intentionally does not display credential screenshots.
- Use unique lab-only credentials. Never publish passwords, keys, personal data or real client/case records.
- A VLAN boundary alone does not guarantee an access policy. Verify the ACL direction, interfaces and both allowed and denied flows, and check that no alternate path bypasses the control.
- Do not expose this lab to a real network or treat Packet Tracer hardening as production-ready security.

## Limitations and potential value

The design is a small simulated network. Its README does not document a completed ACL, firewall, SSH migration, log-alert script, comprehensive negative testing or real deployment. Packet Tracer behaviour and available commands vary by version. The lab is useful for practising segmentation, routing and security verification; it does not prove confidentiality, compliance, resilience or suitability for a real firm.

## Possible improvements

- Implement the Phase 2 controls one at a time and record reproducible positive and negative tests.
- Confirm whether reception and guests should share VLAN 10; if not, split them and document separate policy.
- Add a sanitized topology and concise test matrix with the Packet Tracer version and expected results.
- Revisit management access and secrets, then remove or redact any credentials embedded in images or the saved project.

Built by Elijah Senabulya, Nigel Tech Solutions, Kampala.
