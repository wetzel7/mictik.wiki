### Intro to services, Video 16
1. WHat does the service do?
> What's the purpose, What's the nature, what's it about?
2. What are the important files?
> most services have config files, where are they? are there multiple? does it matter by user? is there a copy?
3. Does the service require a restart?
> for changes to take effect, does it? how do you restart it and not the whole computer? Are there other services that need a restart? is it running by default?
### Exploring Network Configuration, Video 17
* Consider depreciated/changed commands, is it available on the competition machines, is it under a different alias, does it exist at all? 
* Speaks on interfaces and in and out of networking using interfaces
* Speaks on differences between ip a and ifconfig specifically, and even outputs being different based on OS
### Static Configuration in Kali with Interface File, Video 18
1. Stored at /etc/network/interfaces (text file, cd to /etc/network/ to then run cat for the file or text editor right into it
> file should have information in it already, looking like below (maybe who knows)

<img width="206" height="69" alt="{530BC722-379A-4AA7-928A-D623F71F2387}" src="https://github.com/user-attachments/assets/8ba8aa7e-4bc6-4159-90bf-0276360fefd8" />

> will need sudo to edit it
2. Typical setup for manually adding interfaces looks like below (example)
```
auto eth0
iface eth0 inet static
    address 192.168.100.50
    gateway 192.168.100.1
    netmask 255.255.255.0
```
### Static configuration in CentOS, Video 19
* Same concept, different path, located at /etc/sysconfig/network-scripts
* Located in the directory are multiple different files for different interfaces
* Configuration files creates only during install. If you add new NIC after install, you should create file manually or configure NIC trough Network Manager, it would create file.
* can just use nmtui

(example below)

<img width="438" height="379" alt="{101EC5B1-BD49-4AA4-8816-1403DD08BC74}" src="https://github.com/user-attachments/assets/3a1a47bd-1de8-4286-91d5-b92f796fa01b" />

* Once changed, some settings require a restart. you can accomplish this using sudo systemctl restart (service, maybe in this case NetworkManager) and to check the status in one line you would add && sudo systemctl status (service) 
### Statis configuration in ubuntu with netplan, Video 20
