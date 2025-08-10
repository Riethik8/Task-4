# Task 4: Firewall Configuration

**Enabled the firewall**:
   sudo ufw enable

**Blocked Telnet (Port 23)**:
   sudo ufw deny 23

**Allowed SSH (Port 22)**:
   sudo ufw allow 22

**Verified firewall rules**:
   sudo ufw status numbered

**Tested the block on port 23** using Telnet:
   telnet localhost 23

It checks each incoming and outgoing data packet against a set of rules

Based on these rules, it allows, blocks, or drops the packet