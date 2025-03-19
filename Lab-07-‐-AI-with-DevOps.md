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

**Disable SMBv1**

* Create playbook
   * nvim disable_smbv1.yml
* Fill out like this:

![image](https://github.com/user-attachments/assets/f4f7010c-61d6-4da5-b6f4-33971b53c735)

* Run the playbook
   * ansible-playbook -i /home/deployer/ansible/inventory.txt disable_smbv1.yml -u connor.mccracken-adm@connor.local --ask-pass

### **AD DS GPO Hardening**

**Restrict RDP to Admins only**

* Create the playbook
   * nvim restrict_rdp.yml
* Fill out like this:

![image](https://github.com/user-attachments/assets/07365144-6320-4b49-9b30-f37153999c6c)

* Run the playbook
   * ansible-playbook -i /home/deployer/ansible/inventory.txt restrict_rdp.yml -u connor.mccracken-adm@connor.local --ask-pass

### **Disable Anonymous SAM Enumeration**

* Create playbook 
   * nvim disable_sam_enmu.yml 
* Fill out like this:

![image](https://github.com/user-attachments/assets/a1f875b8-8e33-4fcb-ab01-3bdb753f597c)

* Run the playbook
   * ansible-playbook -i /home/deployer/ansible/inventory.txt disable_sam_enmu.yml -u connor.mccracken-adm@connor.local --ask-pass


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

### **disable_smbv1.yml**

![image](https://github.com/user-attachments/assets/5daa6553-aa8e-4d7b-a2e7-387a41e1c644)

![image](https://github.com/user-attachments/assets/0793098d-67e5-47e5-8270-273613509e78)

![image](https://github.com/user-attachments/assets/623fb353-3312-4463-8aad-3aa7b735b7e2)

### **restrict_rdp.yml**

![image](https://github.com/user-attachments/assets/e6a416ac-aa38-4e8f-b606-5d7f16b52015)

![image](https://github.com/user-attachments/assets/64a5fcf8-0e36-425c-9154-0a168a97607a)

![image](https://github.com/user-attachments/assets/d9a0d92a-132d-4d26-8f66-68d3999e84d1)

### **disable_sam_enum.yml**

![image](https://github.com/user-attachments/assets/2bdd0f6c-58da-46b9-91a6-b6b2dd7aedfd)

![image](https://github.com/user-attachments/assets/ca24fcdd-6cf2-4199-8734-ef5496d657a1)

![image](https://github.com/user-attachments/assets/23b0e910-927f-4523-8170-daae0ad2736b)

# Important Facts