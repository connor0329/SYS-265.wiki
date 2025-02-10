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

