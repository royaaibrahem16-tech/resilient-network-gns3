# Resilient Network Design with Automatic Failover and Firewall Redundancy using GNS3

## Project Overview
This project simulates a resilient network using GNS3. The network includes a primary path and a backup path between PC1 and PC2. If the primary path fails, traffic is redirected through the backup path to maintain connectivity.

## Topology
- PC1 is connected to R1.
- PC2 is connected to R3.
- R1 and R3 form the primary path.
- R2 provides the backup path between R1 and R3.
- FW1 and FW2 were added as FortiGate firewall redundancy components.

## Primary Path
PC1 → R1 → R3 → PC2

## Backup Path
PC1 → R1 → R2 → R3 → PC2

## Tools Used
- GNS3
- Cisco Routers
- VPCS
- FortiGate Firewall
- QEMU VM

## Files Included
- Project Report in DOCX format
- Presentation Slides in PPTX format
- Screenshots of topology and testing
- GNS3 project files if available

## Testing
The project was tested using ping and trace commands. The primary path was tested first, then the primary link was shut down to verify failover through R2.
