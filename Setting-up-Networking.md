When you want to make a network card work, you will need to do the following commands.  You should do it after the Hard Drive is setup, so the information is not lost.

This will enable the card to get it an IP address.

`ip link set eth1 up && ip addr add 192.168.2.1/30 dev eth1 && ip route add default via 192.168.2.2 && echo nameserver 1.1.1.1 > /etc/resolv.conf`

Now the internet card will work, and everything will be setup.