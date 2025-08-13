# Task4-Setup-and-Use-a-UFW-Firewall-on-Linux
Configure and test basic firewall rules to allow or block traffic.
Firewalls are essential for securing systems by controlling incoming and outgoing network traffic based on predetermined security rules. This guide provides step-by-step instructions to set up and test basic firewall rules.
 Linux: firewall
   firewall is a dynamic firewall manager for Linux operating systems.
   Install firewall:
   sudo apt install UFW
   Start and Enable firewall:
   sudo systemctl start UFW
   sudo systemctl enable UFW
   Check firewalld Status:
   sudo UFW -cmd --state
   To allow port:
   sudo ufw allow 20/tcp
   Check status of allowed port:
   sudo ufw status verbose 
   To block port:
   sudo ufw deny 23/tcp
   sudo ufw status verbose

Practice :Always back up existing firewall configurations before making changes.

          Apply rules incrementally and test after each change.

          Document all changes for future reference.

