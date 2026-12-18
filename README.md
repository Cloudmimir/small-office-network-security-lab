# Small Office Network Security Lab (Cisco Packet Tracer)

A segmented small-office network built and secured in Cisco Packet Tracer,
with separate Staff, Guest and IT networks.

## Goal
Segment traffic by department, automate addressing, secure device access,
and keep Guest users away from internal resources.

## Topology
![Topology](screenshots/01-topology.png)

## Addressing (IPv4)
| VLAN | Name  | Subnet          | Gateway      |
|------|-------|-----------------|--------------|
| 10   | STAFF | 192.168.10.0/24 | 192.168.10.1 |
| 20   | GUEST | 192.168.20.0/24 | 192.168.20.1 |
| 30   | IT    | 192.168.30.0/24 | 192.168.30.1 |

IT server (DNS): 192.168.30.10 (static)

## What I configured
- VLANs and access ports on the switch
- 802.1Q trunk and router-on-a-stick subinterfaces (inter-VLAN routing)
- DHCP pools for each VLAN
- DNS server with an A record (files.office.local)
- SSH v2 with local login (Telnet disabled)
- Port security (sticky MAC, shutdown on violation)
- Extended ACL blocking Guest from Staff and IT
- WPA2-PSK (AES) Wi-Fi, placed in the Guest VLAN

## Verification

*VLANs and port assignments*
![VLANs](screenshots/02-vlan-brief.png)

*Trunk to the router*
![Trunk](screenshots/03-trunk.png)

*Router subinterfaces (one per VLAN)*
![Router interfaces](screenshots/04-router-interfaces.png)

*DNS resolution and routing between VLANs*
A Staff PC reaches the IT server by IP and by name.
![DNS and ping](screenshots/05-dns-ping.png)

*SSH access to the router*
![SSH](screenshots/06-ssh-login.png)

*Port security*
![Port security](screenshots/07-port-security.png)

*ACL: Guest blocked from Staff and IT*
![ACL blocked](screenshots/08-acl-blocked.png)

*ACL match counts*
![ACL matches](screenshots/09-acl-matches.png)

*WPA2 Wi-Fi*
![Wi-Fi](screenshots/10-wifi.png)

*DHCP was configured and working for all three VLANs (devices received
addresses from their own pools); a dedicated screenshot is not included.*

## Troubleshooting
- *ACL not blocking:* the list was named GUEST-IN but applied as
  GUEST_IN. I found the mismatch with show access-lists and
  show ip interface g0/0.20, re-applied it, and confirmed the deny
  rules matched traffic.
- *SSH key generation:* crypto key generate rsa modulus 2048 was
  rejected, so I used the interactive form and entered 2048 at the prompt.

## What I learned
Building this lab reinforced how VLAN segmentation and Extended ACLs work together to enforce least-privilege access—ensuring guest devices stay isolated from sensitive internal servers while still getting DHCP and Wi-Fi access. It also highlighted how small syntax details (like a hyphen vs. underscore in an ACL name) can silently break security policies, making show verification commands essential during deployment.

## Files
- small-office-network-security.pkt (Packet Tracer project)
- screenshots/
