# Lab

### **Controller Setup**

**Network Setup**

* Before anything change the network adapter to the LAN
* Upgrade and update all of your packages 
   * sudo apt update
   * sudo apt upgrade
* Edit the network config file 
   * sudo vi /etc/netplan/00-installer-config.yaml

<img width="406" alt="image" src="https://github.com/user-attachments/assets/c94c65a0-337b-4b39-9187-3eae6df0291a" />

* Apply the changes
   * sudo netplan apply
* Verify network configs
   * ip a

**Change hostname**

* Change your hostname to "controller-connor"   
   * hostnamectl hostname controller-connor
* Verify the change
   * hostnamectl hostname

**Create sudo named users (connor) and (deployer)**

* Create named sudo user "connor"
   * sudo adduser connor
   * sudo usermod -aG sudo connor
* Create named sudo user "deployer"
   * sudo adduser deployer
   * sudo usermod -aG sudo deployer

### **Ansible1 and Ansible 2 setup**




