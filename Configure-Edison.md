```
# configure_edison --setup
# rfkill unblock bluetooth
# hciconfig hci0 up
# vi /etc/opkg/base-feeds.conf
# opkg update
# opkg upgrade nodejs
# opkg install bluez5-dev
# opkg install git
# npm install forever -g
# ssh-keygen -t rsa -b 4096 -C factory4@cosmoway.net
# cat ~/.ssh/id_rsa.pub
# git clone git@github.com:cosmoway/sesame-edison.git
# cd sesame-edison/
# git checkout dev
# touch devices.txt
# npm install
# npm start

# vi /etc/rc.local
# chmod 755 /etc/rc.local
# ln -s /home/root root
# halt
```