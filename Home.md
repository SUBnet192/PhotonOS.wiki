* Deploy OVA PhotonOS 4.0 GA using OVA (https://github.com/vmware/photon/wiki/Downloading-Photon-OS)
* Set IP Address, Gateway, DNS (https://www.johnborhek.com/operating-systems/linux/photon-os/setting-static-ip-photon-os/)
* Set Hostname
1. /etc/hosts
2. /etc/hostname
* Set Timezone (https://www.elasticsky.de/en/2019/10/setting-timezone-in-photon-os/)
* Set NTP Server service
1. Edit /etc/ntp.conf
tinker panic 0
restrict default kod nomodify notrap nopeer noquery
restrict 127.0.0.1
restrict -6 ::1
driftfile /var/lib/ntp/drift/ntp.drift

server 0.ca.pool.ntp.org
server 1.ca.pool.ntp.org
server 2.ca.pool.ntp.org
	
`iptables -A INPUT -i eth0 -p udp --dport 123 -j ACCEPT`

`iptables-save >/etc/systemd/scripts/ip4save`

`ip6tables-save >/etc/systemd/scripts/ip6save`

`systemctl enable ntpd`

`systemctl start ntpd`