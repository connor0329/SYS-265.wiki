# Lab

### **Web01 setup**

* Make sure before powering up that it is on the LAN
* Login, Username (root) Password (Ch@mpl@1n!22)
* Open nmtui, "nmtui"
* Fill out Ipv4 configurations like this:

![image](https://github.com/user-attachments/assets/d9e678da-614a-44c9-8d72-5551c1cfe687)

* Change hostname via nmuti to, "web01-connor"


### **Configure fw01 SNMP service**

* Power on wks01
* Login as domain admin, Username (connor.mccracken-adm@connor.local) Password (Lacrossekid3)
* Open up chrome and go to pfsense, "https://10.0.5.2"
   * Username (admin) Password (pfsense)
* Click on the 3 lines in the top right, services, SNMP
* Fill out the fields like this:

![image](https://github.com/user-attachments/assets/daa2bb8f-c7c7-44eb-9fed-1f710bd9b464)

* Swap out system contact for your name, Connor McCracken

**Restart SNMP**

* Click the 3 lines in top right again, status, services
* Locate the SNMP service
* Restart it by clicking the restart icon (two arrows in a circular formation)


