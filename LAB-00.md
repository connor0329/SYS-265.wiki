# Lab

### **Pre-configs FW01**

* Edit fw01 settings so that it has a LAN and WAN network adapter
![image](https://github.com/user-attachments/assets/6ad6fb46-e705-4d7d-8149-9953d16f79cc)

### **Config for FW01**

**WAN Config**

* Type "2" to Set IP addresses, Type "1" to select WAN
* "No" to config via DHCP
* Enter the new WAN IP address, "10.0.17.114", enter the bit count "24"
* Enter the Upstream Gateway, "10.0.17.2" 
* "No" to IPv6 address via DHCP
* Click "Enter" for no WAN IPv6 address
* "No" for revert to HTTP

**LAN Config**

* Type "2" to Set IP addresses, Type "2" to select WAN
* Enter the new LAN IP address, "10.0.5.2", enter the bit count "24"
* For a LAN press "Enter" for none
* Click "Enter" for no LAN IPv6 address
* "No" to enable the DHCP server
* "No" for revert to HTTP

### **"WKS01 Config"**

* 
