```
# configure_edison --setup
# vi /etc/opkg/base-feeds.conf
src/gz all http://repo.opkg.net/edison/repo/all
src/gz edison http://repo.opkg.net/edison/repo/edison
src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32

# mkdir /home/root/boot-backup
# cp -rp /boot/* /home/root/boot-backup/
# umount /boot
# mkfs.vfat -v -nboot -F16 /dev/mmcblk0p7
# mount /boot
# cp -rp /home/root/boot-backup/* /boot

# opkg update
# opkg upgrade
# opkg install bluez5-dev
# opkg install libusb-1.0-dev
# opkg install git
# npm install forever -g
# rfkill unblock bluetooth
# hciconfig hci0 up
# ssh-keygen -t rsa -b 4096 -C factory4@cosmoway.net
Generating public/private rsa key pair.
Enter file in which to save the key (/home/root/.ssh/id_rsa): 
Created directory '/home/root/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/root/.ssh/id_rsa.
Your public key has been saved in /home/root/.ssh/id_rsa.pub.

# cat ~/.ssh/id_rsa.pub
# git clone git@github.com:cosmoway/sesame-edison.git
# cd sesame-edison/
# git checkout dev
# touch devices.txt
# npm install
# npm start

# vi /etc/rc.local

#!/bin/sh

/usr/bin/node /usr/bin/forever start \
  -p /var/run/forever \
  --pidfile /var/run/node-app.pid \
  -l /var/log/node-app.log -a \
  -d /home/root/sesame-edison/ \
  /home/root/sesame-edison/server.js

# chmod 755 /etc/rc.local
# ln -s /home/root /root
# halt
```