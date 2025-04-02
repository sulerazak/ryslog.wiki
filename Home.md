Welcome to the ryslog wiki!



1. sudo apt update
2. sudo apt install rsyslog
3. @ /etc/rsyslog.conf, uncomment 
# provides UDP syslog reception
**module(load="imudp")**
**input(type="imudp" port="514")**

# provides TCP syslog reception
**module(load="imtcp")**
**input(type="imtcp" port="514")**

4. sudo systemctl start rsyslog
sudo systemctl enable rsyslog
sudo systemctl start rsyslog
sudo systemctl enable rsyslog
sudo systemctl status rsyslog

Ensure ufw is enabled and check if port 514 is allowed
ufw enable
ufw allow 514/tcp
ufw allwo 514/udp

Use telnet {IP} to verify if port reachable

# Monitor Logs
tail -f /var/log/syslog
