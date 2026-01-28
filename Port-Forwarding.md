### Overall initial set up and port forwarding 

---

- log into Kali box via creds
- Go onto web browser/Firefox. 
- go to scoreboard log in and check ip/team

### Code 
- `/interface print` 
- `/ip address add address=172.x.x.x/16 interface etherX`
- `/ip address add address=192.168.x.x/16 interface etherX`

---

### Kali

- Go to kali settings network 
- turn on wired connection, go to settings -> ipv4
- Change it to manual, set Ip address 192.168.x.2
- Change Gateway to 192.168.x.1
- Open terminal enter the following 
- `sudo su`
- `cd`
- `systemctl start apache2`
- `vi /var/www/html/index.html`
- Change the team number to yours

---

### mikrotik
- go to website 172.x.x.x:8080 log in 
- under quick edit ethernet, change gateway 172.x.x.x
- scroll down and turn on "NAT"
- then click "Port Mapping"
- once in port mapping select new
- port 80, ip address 192.168.x.x, to port 80




