### Firewall Setup for Linux VPS

Ubuntu 16.04 servers can use the UFW firewall to make sure only connections to certain services are allowed. We can set up a basic firewall very easily. However, if you are running a VPS in a cloud provider (such as AWS, Vultr, or Azure), then it’s better to use their security groups and permissions.

Check if the firewall is installed and enabled:

`sudo ufw status`

Then disable the firewall while we configure it:

`sudo ufw disable`

Lets allow all needed protocols and ports:

`sudo ufw default allow outgoing`

`sudo ufw default deny incoming`

`sudo ufw allow openssh`

`sudo ufw allow ssh/tcp`

`sudo ufw limit ssh/tcp`

`sudo ufw allow 21523/tcp`

`sudo ufw allow 21524/tcp`

`sudo ufw logging on`

`sudo ufw enable`

Now we can check the status of the firewall by typing the following command:

`sudo ufw status`

