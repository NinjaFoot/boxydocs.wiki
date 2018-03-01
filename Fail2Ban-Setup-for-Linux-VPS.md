### Fail2ban Setup for Linux VPS

For an added layer of protection on your masternode VPS, you can install Fail2ban. Fail2ban will stop attempts by intruders on the internet from running non-stop dictionary attacks against your system. After 10 failed login attempts from a single IP address, it will block that IP address from trying to login again for 10 minutes.

To install Fail2ban, type the following commands in your terminal:

`sudo apt -y install fail2ban`

`sudo systemctl enable fail2ban`

`sudo systemctl start fail2ban`
***
Further information about Fail2ban can be found here: [https://www.fail2ban.org](https://www.fail2ban.org)
***

