# Network Controls and Verification

The team used a virtual lab to configure and test network services, segmentation, remote access, and traffic monitoring. The checks compared documented policy with observed client behavior, service responses, and security logs.

## Controls and Evidence

| Area | Implementation | Verification and observations |
| --- | --- | --- |
| Base network services | Configured OPNsense routing, DHCP, DNS forwarding, and time synchronization for Ubuntu clients and an Apache lab server. | The team confirmed DNS resolution and verified that a client synchronized its clock through the firewall. |
| VLANs and firewall policy | Created separate administrative and server VLANs with DHCP and inter-segment filtering. The team reviewed where rules applied as traffic moved between the lab interfaces. | The tested VLAN interfaces obtained addresses. Selected DNS and web connections from the server VLAN succeeded, while tested paths to internal networks were blocked. |
| Remote access | Configured OpenVPN with server and client certificates issued by a lab CA and added firewall policy for VPN clients. | The remote-client test included a web-service reachability check. |
| Enterprise wireless | Configured an access point and a containerized FreeRADIUS service for WPA2-Enterprise. Compared server-side authentication with the wireless client flow. | A direct RADIUS authentication test passed. The server logs confirmed receipt of wireless authentication requests. |
| Intrusion detection and prevention | Enabled Suricata with selected Emerging Threats Open rule groups, then evaluated inline prevention separately. | The team observed an IDS alert in detection mode and checked management access during the inline evaluation. |

## Technical Takeaways

- Test both permitted and restricted traffic to check whether segmentation matches the intended policy.
- Check tunnel state and service reachability separately when validating remote access.
- Use server logs and direct authentication checks to isolate where a wireless login flow needs closer inspection.
- Include management access in the checks when evaluating inline prevention.
