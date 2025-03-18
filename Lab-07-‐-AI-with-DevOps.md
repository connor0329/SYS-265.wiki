# Lab

### **Creating Theme 1**

**Setup**

* ssh to controller on the deployer account
   * ssh deployer@controller-connor
* Make and directory for theme 1 and go into that directory
   * mkdir -p ~/ansible-labs/theme1
   * cd ~/ansible-labs/theme1

### **System Administration**

**Check System Uptime Playbook**

* In the theme1 directory create the playbook
   * vi check_uptime.yml
* Fill out like this:

![image](https://github.com/user-attachments/assets/9b9ac0bd-a984-42d2-ab56-aa2e78d14078)

* Edit the inventory.txt file to group linux and windows boxes together like this:

![image](https://github.com/user-attachments/assets/ac6e0d3f-0525-4e1d-84d7-28f42d4f393f)

* Run the playbook
   * ansible-playbook -i /home/deployer/ansible/inventory.txt check_uptime.yml

**Create Admin User Playbook**

* Create the playbook
   * nvim create_admin.yml
* Fill out like this 

![image](https://github.com/user-attachments/assets/863fc8f4-a0ca-49a2-af42-91ad16ec504c)

* Run the playbook
   * ansible-playbook -i /home/deployer/ansible/inventory.txt create_admin.yml

### **System Hardening**

**Disable Root Login**

* Create playbook
   * nvim disable_root.yml
* Fill out like this:

![image](https://github.com/user-attachments/assets/7d5d2f8e-f87a-4996-b9f5-5baae4e9b1d9)

* Run the playbook
   * ansible-playbook -i /home/deployer/ansible/inventory.txt disable_root.yml



# Deliverables

### **check_uptime.yml**

![image](https://github.com/user-attachments/assets/30dce5fc-b933-4849-af2b-ddcf0bf182ba)

![image](https://github.com/user-attachments/assets/8fc5dfc9-40e0-437c-b3ef-ed3eb21e2402)

![image](https://github.com/user-attachments/assets/16088246-9518-4e2c-92a5-fb2294dfa3b8)

### **create_admin.yml**

![image](https://github.com/user-attachments/assets/13cad153-dc2e-448f-99eb-4dafc131ffee)

![image](https://github.com/user-attachments/assets/bb3851c1-41f3-43ce-860c-c7d675ef3529)

![image](https://github.com/user-attachments/assets/eff2cd15-fd13-4e5d-ab4e-d4a9ab17d0e1)

### **disable_root.yml**

![image](https://github.com/user-attachments/assets/5ce495a8-21c9-40ad-9584-deb56b17ed7e)

![image](https://github.com/user-attachments/assets/4e111ec2-733f-437d-af28-acdcf579c70e)

![image](https://github.com/user-attachments/assets/928de620-669e-4416-9ad6-249369598906)


# Important Facts