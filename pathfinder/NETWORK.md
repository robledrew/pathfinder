# Pathfinder Project Structure

## Homelab Network Interfaces Summary

**Host:** ledsvdoc01 (Ubuntu)

### Physical Interfaces
- **enp0s31f6:**
  - MAC: 6c:4b:90:4f:ed:70
  - IPv4: 10.10.10.29/24 (dynamic)
  - IPv6: fd54:1610:44d1:2b3b:6e4b:90ff:fe4f:ed70/64, fe80::6e4b:90ff:fe4f:ed70/64
  - Status: UP

- **wlp2s0:**
  - MAC: a0:c5:89:cd:f3:e3
  - Status: DOWN

### Virtual/Bridge Interfaces (Docker/Containers)
- **docker0:**
  - IPv4: 10.0.0.1/24
  - MAC: 46:17:0a:2f:95:b7
- **br-f9d6c8bf637b**: 10.0.3.1/24
- **br-151765cb85b6**: 172.21.0.1/16
- **br-a899eb9bd21e**: 10.0.4.1/24
- **br-c90833a68289**: 172.19.0.1/16
- **br-d7866f22e88e**: 10.0.2.1/24
- **br-17111aba4393**: 172.18.0.1/16
- **br-5306dffb87d7**: 10.0.5.1/24
- **br-7daa26eb8ecb**: 10.0.1.1/24
- **br-eec912432b00**: 10.0.6.1/24

(Each bridge/virtual interface has corresponding MAC and IPv6 addresses, but for brevity, these are summarized.)

## Project Directory Plan
- **README.md**: Project overview & goals
- **network/**: Network summaries per host/device
- **servers/**: TrueNAS, Ubuntu, Windows Server documentation
- **unifi/**: Network topology & hardware overview
- **automation/**: Scripts, workflows, redeployment docs
- **containers/**: Docker Compose files, container configs
- **playbooks/**: How-tos for redeployment & break/fix

---
Ready to expand on this or add more specific network/interface details?