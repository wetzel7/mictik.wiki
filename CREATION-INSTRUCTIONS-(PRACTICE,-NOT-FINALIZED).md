1. Set INTERNAL and EXTERNAL boxes adapters in proxmox
```
INTERNAL ROUTER
Em0 - Interior
Em1 - Exterior

EXTERIOR ROUTER
Em0 - Exterior
Em1 - Outside
```

2. Change default passwords (reference sheet)
3. Set interface IPs (see interfaces with /Interface Print)
```
/ip address add address=xxx.xx.x.x/xx interface=ether(x)
/ip dhcp-client add interface=ether(x) disabled=no (to enable dhcp client on interface)
```
4. Web Config Setup
```
Change gateway to specifications on exterior (178.18.13.t side)(t will be given in comp supposedly) (gateway will be hackathon router preset for us?)
Enable bridging all lan ports(?) and NAT
apply config
```

### NOTES

how to enable interface to get dhcp /ip dhcp-client add interface=ether(x) disabled=no

/ip address print 

(Prints address of mictik router)

/interface print

(Lists all interfaces and details of hardware (net0 and net1 in proxmox)

/ip address add address=[0.0.0.0/00](http://0.0.0.0/00) interface=____

(Adds address to interface, interface should be one of the listeds with /interface print, not proxmox hardware name)

/ping 0.0.0.0 (self explanatory (hopefully))


ROUTING!!


Yaml files in Ubuntu for IP stuff (mentioned previously, see Ubuntu routing video)


Bringing website online, not really us but 

Sudo systemctl restart apache2 && sudo systemctl status apache2


web interface for mictik 


Whatever website ip is 

Ip:8080 

Whatever password is on router is same for web interface