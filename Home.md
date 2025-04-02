Welcome to the ryslog wiki!



sudo apt update
sudo apt install rsyslog
sudo systemctl start rsyslog
sudo systemctl enable rsyslog
sudo systemctl start rsyslog
sudo systemctl enable rsyslog
sudo systemctl status rsyslog

Ensure ufw is enabled and check if port 514 is allowed
ufw allow 514/tcp
ufw allwo 514/udp

Use telnet {IP} to verify if port reachable