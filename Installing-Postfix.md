1.sudo apt update
2. sudo apt install postfix mailutils

Open the Postfix configuration file
*sudo nano /etc/postfix/main.cf

Add or modify the following lines
_myhostname = your_domain.com_
_mydestination = localhost_
_relayhost = [smtp.your-email-provider.com]:587_
_smtp_use_tls = yes_
_smtp_sasl_auth_enable = yes_
_smtp_sasl_security_options = noanonymous_
_smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd_
_smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt_
Replace your_domain.com with your actual domain and smtp.your-email-provider.com with your SMTP server

Set Up SASL Password
Create the SASL password file
_sudo nano /etc/postfix/sasl_passwd_

Add your SMTP server credentials:

_[smtp.your-email-provider.com]:587 your-email@example.com:your-email-password_

Save and close the file, then secure it:
_sudo chmod 600 /etc/postfix/sasl_passwd_
_sudo postmap /etc/postfix/sasl_passwd_
Restart Postfix
_sudo systemctl restart postfix_

Test Email Sending:
You can test sending an email using the mail command:

_echo "Test email body" | mail -s "Test Subject" recipient@example.com_
