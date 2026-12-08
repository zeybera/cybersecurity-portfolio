# Network Segmentation and Intrusion Detection Lab

The team built a virtual network around an OPNsense firewall. The goal was to separate administrative and server traffic, control access to a lab web service, and evaluate network detection and remote access.

## Key Work

- Built a Proxmox lab with OPNsense, Ubuntu clients, and an Apache web server. Configured routing, DHCP, DNS, and time synchronization.
- Created administrative and server VLANs and tested allowed and denied traffic against the firewall policy.
- Configured OpenVPN with lab-issued certificates and evaluated WPA2-Enterprise authentication with FreeRADIUS.
- Configured Suricata with Emerging Threats Open rules and compared detection mode with inline prevention.

## Selected Results

- Verified DHCP assignment on the tested VLAN interfaces and observed that the server VLAN could reach approved services while the tested paths to internal networks were blocked.
- Observed a Suricata alert during a controlled lab test.
- Confirmed that FreeRADIUS accepted a direct authentication test.

## Tools

Proxmox, OPNsense, Ubuntu, Apache, OpenVPN, FreeRADIUS, and Suricata.

[Read the implementation and verification details](docs/network-controls-and-verification.md).
