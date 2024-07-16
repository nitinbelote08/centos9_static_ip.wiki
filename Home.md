centos 9 static ip process

nmcli con show  or nmcli device
-->

[root@localhost system-connections]# nmcli con show
NAME   UUID                                  TYPE      DEVICE 
ens33  9c14dfa2-9fcc-3880-b1d1-bd2bae6e8dfc  ethernet  ens33  
lo     728d7c30-77ba-44f3-9886-c4c04e3b1b54  loopback  lo   

then run below command

sudo nmcli con modify 'ens33' ipv4.addresses 192.168.189.11/24

sudo nmcli con modify 'ens33' ipv4.gateway 192.168.189.2

sudo nmcli con modify 'ens33' ipv4.dns "1.1.1.1,8.8.8.8"

sudo nmcli con modify 'ens33' ipv4.method manual

sudo nmcli con down 'ens33'

sudo nmcli con up 'ens33'
