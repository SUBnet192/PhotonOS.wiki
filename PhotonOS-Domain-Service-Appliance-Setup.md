The objective is to create a server that hosts a series of simple but useful features for the infrastructure
* NTP server source for AD, vCenter, ESXi, etc.
* Backup repository for the ESXi and vCenter configurations
* NICE-TO-HAVE: rsyslog server relay for Sentinel (NOT compatible natively)

***

1. Deploy OVA PhotonOS 4.0 GA using OVA (https://github.com/vmware/photon/wiki/Downloading-Photon-OS)
2. Set IP Address, Gateway, DNS (https://www.johnborhek.com/operating-systems/linux/photon-os/setting-static-ip-photon-os/)
3. Set Hostname

* Edit _/etc/hosts_
```
# Begin /etc/hosts (network card version)

::1         ipv6-localhost ipv6-loopback
127.0.0.1   localhost.localdomain
127.0.0.1   localhost
127.0.0.1   NEW-HOSTNAME <-----
# End /etc/hosts (network card version)
```
* Edit _/etc/hostname_
```
NEW-HOSTNAME
```

4. Set Timezone (https://www.elasticsky.de/en/2019/10/setting-timezone-in-photon-os/)
```
ln -sf /usr/share/zoneinfo/America/Montreal /etc/localtime
```

5. Set NTP Server service
* Edit _/etc/ntp.conf_

```
tinker panic 0
restrict default kod nomodify notrap nopeer noquery
restrict 127.0.0.1
restrict -6 ::1
driftfile /var/lib/ntp/drift/ntp.drift

server 0.ca.pool.ntp.org
server 1.ca.pool.ntp.org
server 2.ca.pool.ntp.org
```
* Then run the following commands to open the firewall port.
```
iptables -A INPUT -i eth0 -p udp --dport 123 -j ACCEPT
iptables-save >/etc/systemd/scripts/ip4save
ip6tables-save >/etc/systemd/scripts/ip6save
systemctl enable ntpd
systemctl start ntpd
```

6. Prepare repository for VCSA backups (https://virtualg.uk/how-to-backup-vcsa-to-photon-os/)
```
mkdir /vsphere-backups
grouped grp-vcsa
useradd usr-vcsa
passwd usr-vcsa
usermod -g grp-vcsa usr-vcsa
chown root:grp-vcsa /vsphere-backups
chmod 770 /vsphere-backups
```
