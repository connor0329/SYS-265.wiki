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

**Ansible1**

* Make sure you are on the LAN
* Use "nmtui" to configure the network settings:

<img width="534" alt="image" src="https://github.com/user-attachments/assets/c9e79d74-8408-41c5-afcc-1ae58f12f8bc" />

* Change your hostname to "ansible1-connor"
* Create a sudo named user "deployer"
   * sudo adduser deployer
   * sudo passwd deployer (Lacrossekid3)
   * sudo usermod -aG wheel deployer 

**Ansible2**

* Make sure you are on the LAN
* Use "nmtui" to configure the network settings:

<img width="538" alt="image" src="https://github.com/user-attachments/assets/01726e52-aa44-4b0a-95a6-7db59dc7670a" />

* Change your hostname to "ansible2-connor"
* Create a sudo named user "deployer"
   * sudo adduser deployer
   * sudo passwd deployer (Lacrossekid3)
   * sudo usermod -aG wheel deployer 
 
### **Adding Controller, Ansible1 and Ansible2, to AD**

* Log onto mgmt01, open server manager, select DNS, right click DNS, select DNS Manager
* Right click "ad01-connor", "New Host"
* Add controller (10.0.5.90 + controller-connor), ansible1 (10.0.5.91 + ansible1-connor) and ansible2 (10.0.5.92 + ansible2-connor)

### **Install Ansible on Controller**

* sudo apt install ansible sshpass python3-paramiko

### **Create /etc/sudoers.d/sys265 on Controller, Ansible1, and Ansible2**

* On all workstations create /etc/sudoers.d/sys265
   * Make sure you are root (sudo -i)
   * cd /etc/sudoers.d
   * nvim sys265
* Edit the newly made file above to grant the deployer user full sudo privileges and allow the deployer user to run "sudo" commands without entering a password
  
<img width="362" alt="image" src="https://github.com/user-attachments/assets/5076a273-75ac-4492-936b-9ca43f1e769f" />

### **As the deployer user on Controller create an RSA keypair**

* Generate a RSA keypair
   * ssh-keygen -t rsa -b 4096
   * It will ask where to save the key, Press enter to use the default (/home/deployer/.ssh/id_rsa)
* Enter a secure passphrase (Lacrossekid3)
* The private key and public key are now stored in 
   * Public Key: /home/deployer/.ssh/id_rsa.pub
   * Private Key: /home/deployer/.ssh/id_rsa

### **Copy the Public Key to ansible1 and ansible2**

* Copy the public key to both deployer users on ansible1 and ansible2 for passwordless authentication
   * ssh-copy-id deployer@ansible1
   * ssh-copy-id deployer@ansible2

### **Set up the following directory hierarchy and inventory file on controller**

* Create the ansible/roles directory to organize and manage reusable automation tasks in ansible
   * mkdir -p ansible/roles
* Change into that directory
   * cd ansible
* Create the inventory file with the hostnames for the ansible machines in it
   * echo ansible1-connor >> inventory.txt
   * echo ansible2-connor >> inventory.txt
* Run an ansible ad-hoc ping test to verify connectivity to ansible1 and ansible2 listed in inventory.txt
   * ansible all -m ping -i inventory.txt

### ****

# Deliverables

### **Deliverable 1.  A screenshot similar to the one below showing an SSH session from mgmt01 to controller and within that session a DNS lookup for controller against ad01, pinging ansible1, ansible2 and champlain.edu**

<img width="659" alt="image" src="https://github.com/user-attachments/assets/e689cf18-5b02-41bf-b9cc-1153a5a6ecd5" />

Proves everything is configured correctly via a successful DNS lookup between controller and ad01 as well as ping responses from ansible1, ansible2, and champlain.edu

### **Deliverable 2.  Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user.  Provide a screenshot similar to the one below.**

<img width="296" alt="image" src="https://github.com/user-attachments/assets/be7cea49-a24d-4cd3-988e-dfd27d453116" />

Shows you can log into "controller" as my named sudo user, that I can switch to deployer user, and that the deployer user also has sudo privileges by being able to execute the command "sudo -i"

### **Deliverable 3.  Provide a screenshot similar to the one below, indicating a successful ansible installation:**

<img width="703" alt="image" src="https://github.com/user-attachments/assets/7e1935a1-8f92-45af-8bc1-9c642570e5df" />

Shows a successful ansible install on controller

### **Deliverable 4.  Demonstrate passwordless ssh with rsa authentication to both ansible1 and ansible2 from the controller.  Provide a screenshot similar to the one below that shows passwordless authentication and then passwordless elevation to root on each system.**

<img width="557" alt="image" src="https://github.com/user-attachments/assets/94e85c82-634e-4cf2-a296-00e59955ba48" />

Passwordless ssh with rsa authentication from controller to both ansible1 and ansible2 as well as eleveation to root showing I have the correct permissions

### **Deliverable 6.  Provide a screenshot that shows some aspect of Webmin's logged-in interface like the one shown below:**

<img width="725" alt="image" src="https://github.com/user-attachments/assets/ea96d827-fa8b-499a-ad1d-5187b8483d47" />

Webmin's browser interface 

### **Deliverable 7:  Deploy a different role to ansible1.  Provide a screenshot of your successful playbook execution**

<img width="739" alt="image" src="https://github.com/user-attachments/assets/1a2e470b-4323-47db-9a3c-8017afc6aa90" />

Role that install epel-release or the "epel repo"

### **Deliverable 8:  Provide a screenshot of your new service functionality from a remote client perspective.**

<img width="615" alt="image" src="https://github.com/user-attachments/assets/9bb16dc8-83bc-48ff-9fc5-369d67fece0b" />

The previous script in the above deliverable install epel-release on ansible1, here when I try to download it you can see its already installed

### **Deliverable 9.  Provide a screenshot that shows a successful ssh login to a powershell prompt from controller to mgmt01 similar to the one below.**

<img width="476" alt="image" src="https://github.com/user-attachments/assets/405da6aa-4ca3-4ce5-864d-66977cf40b34" />

Successful ssh login to a powershell prompt from controller to mgmt01

### **Deliverable 10.  Provide a screenshot similar to the one below that shows a successful win_ping from controller to mgmt01.**

<img width="731" alt="image" src="https://github.com/user-attachments/assets/291d1675-8e08-4248-ab4b-2b909418de7e" />

Successful win_ping from controller to mgmt01

### **Deliverable 11.  Rerun the playbook with successful pings on wks1 and mgmt1 similar to the one below**

![image](https://github.com/user-attachments/assets/9085fb16-209d-49da-adb8-73462eeacacd)

Successful pings on wks1 and mgmt1

### **Deliverable 12.  Provide a screenshot showing the successful playbook run and software Installation**

![image](https://github.com/user-attachments/assets/ca124b13-9150-4da0-89db-8dcd442c1850)

Successful playbook run and software install of firefox and 7zip on wks01 and mgmt01

### **Deliverable 13.  Provide a screenshot from an ssh session to mgmt01 that displays installed packages similar to the one below, notepad++ should be there.**

![image](https://github.com/user-attachments/assets/77376680-3622-438c-8054-8f134509daef)


# Important Facts

### **What is Ansible**

* Ansible is an automation tool used to manage and configure multiple systemcs (Linux and Windows) from a centralized controller

**Role of Ansible in the Lab**

1. Controller Machine (controller)

* The controller is where Ansible is installed and executed
* It uses SSH to connect to managed nodes (ansible1 and ansible2) and runs commands remotely

2. Managed Nodes (ansible1 and ansible2)

* These are the systems Ansible controls
* The deployer user is set up for passwordless SSH so Ansible can execute commands without requiring a password 

3. Automation Tasks

* Ansible is used to automate system setup, software installations, and configuration
* You will write playbooks (YAML files) to define tasks and apply them to multiple hosts at once

### **What are the sudo named users, "deployer" for**

* The deployer user is created on controller, ansible1 and ansible2 to facilitate automation with Ansible
   * The user is given passwordless sudo privileges to ensure smooth execution of Ansible playbooks and remote commands

**Why is deployer used**

1. Centralized Automation User

* Deployer is used by Ansible on the controller to execute tasks on ansible1 and ansible2 via SSH

2. Runs Ansible Playbooks and Commands

* Since Ansible requires administrative privileges to manage system configurations, "deployer" is granted sudo access without a password

**How deployer Works**

1. On the Controller

* deployer runs Ansible commands and playbooks
* It has an SSH keypair that allows it to connect to ansible1 and ansible2 without a password

2. On Ansible Hosts (ansible1 and ansible2)

* The deployer user exists with passwordless sudo 
* It allows Ansible to install packages, configure services, and make system changes without requiring manual intervention

### **Why are we making "/etc/sudoers.d/sys265" on Controller, Ansible1, and Ansiible2**

* The /etc.sudoers.d/sys265 file is created on controller, ansible1, and ansible2 to allow the deployer user to run sudo commands without a password


### **What is the RSA keypair used for**

* The RSA key pair is used to enable passwordless SSH authentication for the deployer user on the controller to ansible1 and ansible2

**How it works**

1. The deployer user on controller generates a RSA key pair

* Private key (id_rsa) -> Stays on the controller
* Public Key (id_rsa.pub) -> Gets copied to /.ssh/authorized_keys./. on ansible1 and ansible2

2. When deployer@controller-connor SSHs into deployer@ansible1-connor or deployer@ansible2-connor,

* Instead of entering a password, the remote system checks for the matching public key in /.ssh/authorized_keys
* If the key matches, SSH automatically authenticates the connection

### **What does copying the public key to ansible1 and ansible2 do**

### **What does the inventory file do**

### **What is ad-hoc**