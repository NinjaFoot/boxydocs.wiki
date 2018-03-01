### Creating a Swap File on a Linux VPS


If you have less than 2GB of RAM allocated for your VPS, the compile step may result in an error due to insufficient RAM. To remedy this, you can create a swap file. The swap file makes space on your hard drive that the server can use as simulated extra RAM. Run these commands to make a swap file:

`sudo fallocate -l 4G /swapfile`

`sudo chmod 600 /swapfile`

`sudo mkswap /swapfile`

`sudo swapon /swapfile`

The above commands changes have enabled the swap file for the current session. However, if we reboot, the server will not retain the swap settings automatically. We can change this by adding the swap file to our **/etc/fstab** file.

You can add the swap file information to the end of your **/etc/fstab** file by typing:

`echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab`

If you previously had issues with the compile step of the guide, try compiling again now that you have created the swap file on your server. 