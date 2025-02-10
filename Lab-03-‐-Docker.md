# Lab

### **Docker01 Setup**

* Make sure it is on the LAN

**Network Config**

* Since the Docker system is running on Ubuntu 20.04 cloud server we will need to edit the "Netplan" config file to change the Network config
* Once in the config file edit and make these changes:

<img width="431" alt="image" src="https://github.com/user-attachments/assets/b1f79254-b46f-4ba1-9f38-f39ca9aa70bd" />

* Here is a list of the few things you will need to edit or change
   * Network Interface: ens160
   * Addresses (Your static IP address): 10.0.5.12/24
   * Gateway4 (Your Gateway Address): 10.0.5.2
   * Nameservers followed by Addresses (Your DNS Servers): 10.0.5.5 & 8.8.8.8
   * Search (Your domain): connor.local

**Hostname**

First Step

* To permanently change the hostname first you will need to modify the hostname file
* Type, "sudo vi /etc/hostname", once in edit the file like this:

<img width="180" alt="image" src="https://github.com/user-attachments/assets/5e53f399-a49e-4834-8610-809ccf3404a0" />

Second Step

* Next you will have to update the hosts file
* Type, "sudo vi /etc/hosts"
* Edit this line to be "docker01-connor":

<img width="445" alt="image" src="https://github.com/user-attachments/assets/e00c6dae-4eac-4a53-b65f-799a5160ff18" />

Third Step

* Since were using an Ubuntu Cloud Server, "cloud-init" might reset the hostname on reboot
* To stop this edit, "sudo vi /etc/cloud/cloud.cfg"
* Change the "preserve_hostame" line from "false" to "true":

<img width="589" alt="image" src="https://github.com/user-attachments/assets/a074b57c-8b91-43f9-8cfc-7b1e700fba20" />

Fourth Step

* To make sure everything worked we are going to reboot and check
* Type "sudo reboot"
* After rebooting, type "hostnamectl" to make sure it says "docker01-connor"

**Sudo Named User**




### **Important Facts**

**What is an Ubuntu Cloud Server, specifically "20.04"**

**What is Netplan**

**Why do you have to do so much to change the hostname**

**What is Docker and what is it used for**



