# Lab

### **Git on docker01**

**Install**

* sudo apt install git -y

**Clone your Github repo from the docker project**

* git clone https://github.com/connor0329/Docker-Project
* Go into the newly made directory
   * cd Docker-Project

**Add, Commit, and Push your files**

* Write the text "docker01 configuration" into the README.md file just cloned from the "Docker-Project" repo
   * echo "docker01 configuration" > README.md
* Stage all changes (new, modified, and deleted files) in the current directory (Docker-Project) for the next commit
   * git add .
* Confirm that "README.md" has been modified and is staged for commit
   * git status

<img width="401" alt="image" src="https://github.com/user-attachments/assets/6506af06-f7d2-443b-8e1c-686ec1d1a0c0" />

* Set the Git user email to your user and email for commits made from your system
   * git config user.email connor0329@mymail.champlain.edu
* Add your user name
   * git conifg --global user.name "connor0329"
* Download GitHub CLI so you can interact with Github repositories directly from the command line
   * curl -fsSL https://cli.github.com/packages/rpm/gh-cli.repo | sudo tee /etc/yum.repos.d/github-cli.repo 
   * sudo apt install gh
* Authenticate with Github, so you can clone, push and pull from private repositories without always entering credentials
   * gh auth login
   * Select "Github.com", "HTTPS"
   * Type "y"
   * Select Paste an Authentication token
   * Go to github.com, open settings, select developer settings
   * Select personal access tokens, tokens classic, generate new token
   * Copy and paste your authentication token
* Save your changes to your repository with the message "modified the readme"
   * git commit -m "modified the readme"
* Upload your local repository changes to your Github repo
   * git push

### **Git on mgmt01**

**Install**

* Open up your web browser and install the 64-bit Git for Windows

**Clone your repo**

* Open Git Bash
* Clone your repository
   * git clone https://github.com/connor0329/Docker-Project

**Modify your repo**

* Go into the newly made directory from the clone
   * cd Docker-Project
* Make a new directory "mgmt01"
   * mkdir mgmt01
* Echo "hostname" into a README.md file 
   * echo hostname >> README.md
* Add the new README.md file to staging area
   * git add .
* Check the status 
   * git status
* Commit the changes
   * git commit -m "Added mgmt01 directory and README file"
* Push the changes to your repository
   * git push

### **Git on web01**

**Install**

* dnf install git -y

**Clone your Github repo from the docker project**

* git clone https://github.com/connor0329/Docker-Project
* Go into the newly made directory
   * cd Docker-Project

**Setup Github CLI**

* Add your Github username and email
   * git config user.email connor0329@mymail.champlain.edu
* Download GitHub CLI so you can interact with Github repositories directly from the command line
   * curl -fsSL https://cli.github.com/packages/rpm/gh-cli.repo | sudo tee /etc/yum.repos.d/github-cli.repo 
   * dnf -y install gh
* Authenticate with Github, so you can clone, push and pull from private repositories without always entering credentials
   * gh auth login
   * Select "Github.com", "HTTPS"
   * Type "y"
   * Select Paste an Authentication token
   * Go to github.com, open settings, select developer settings
   * Select personal access tokens, tokens classic, generate new token
   * Copy and paste your authentication token

**Creating directories and a shell script**

* Create a linux/ directory and two directories (public-keys and centos7) inside linux/
   * mkdir -p linux/{public-keys,centos7}
* Create the "secure-ssh.sh" file in the "centos7" directory
   * vi centos7/secure-ssh.sh
* Make the "secure-ssh.sh" script executable so it can be run directly
   * chmod +x centos7/secure-ssh.sh

**Add, Commit, and Push your files**

* Add the new directories and files to staging area
   * git add .
* Check the status 
   * git status
* Commit the changes
   * git commit -m "secure ssh"
* Push the changes to your repository
   * git push

**Create a RSA Keypair on web01**

* Change directories to the public-keys directory
   * cd linux/public-keys
* Generate an RSA key pair for SSH authentication with the comment "sys265" to identify the key
   * ssh-keygen -t rsa -C "sys265"
   * This is used for passwordless SSH login between web01 and docker01
* Copy your public SSH key (id_rsa.pub) from the ~/.ssh/ directory
   * cp ~/.ssh/id_rsa.pub

**Add, Commit, and Push your public key**

* Add your public key to staging area
   * git add .
* Check the status 
   * git status
* Commit the changes
   * git commit -m "public key"
* Push the changes to your repository
   * git push

### **Pull to synchronize your repo on docker01**

* Use pull to update your local repo on docket
   * git pull

### **Create a User that can only login via RSA Private Key on docker01**

* Create a User "sys265" and give it a home directory "/home/sys265"
   * useradd -m -d /home/sys265 -s /bin/bash sys265
* Make a .ssh directory within the newly created home directory
   * mkdir /home/sys265/.ssh
* Copy the public SSH key from the "linux/public-keys" directory to the "authorized_keys" file of the sys265 user
   * cp linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys
   * Allows for passwordless SSH authentication for sys265 using the private key
* Make sure only the "sys265" user can access their .ssh directory
   * chmod 700 /home/sys265/.ssh
* Ensure only the file owner (sys265) can read and write the "authorized_keys file
   * chmod 600 /home/sys265/.ssh/authorized_keys
* Change the ownership of the .ssh directory and its contents to the "sys265" user and group
   * sudo chown -R sys265:sys265 /home/sys265/.ssh

### **Modify the secure-ssh.sh script to create a passwordless SSH user**

* Edit the "secure-ssh.sh script like this:

<img width="583" alt="image" src="https://github.com/user-attachments/assets/98cfae43-5f92-4fae-a786-b68f37c75e7b" />

* Make the script executable
   * chmod +x secure-ssh.sh
* Add, commit, and push 
* On docker01 make sure to update your local repository
   * git pull



# Deliverables

### **Deliverable 1. A screenshot similar to the following that shows the configuration files (not your wiki) added to your github site.  Note how the README.md is displayed**

<img width="696" alt="image" src="https://github.com/user-attachments/assets/db7dfc7b-22a8-42d7-bc89-9a8aeb9b8959" />

Confirming that the README file was properly modified on the Github website as well as showing the message associated with the git commit

### **Deliverable 2.  Provide a screenshot similar to the one above**

<img width="713" alt="image" src="https://github.com/user-attachments/assets/ccbafff2-04e6-49ec-aeda-659a7bc1a403" />

A before/after view where "README.md" is first deleted and then restored

### **Deliverable 3.  Screenshot similar to the one below**

<img width="728" alt="image" src="https://github.com/user-attachments/assets/8a925378-4272-49e0-94c4-fcfa3fb40e38" />

Github repository after successfully adding, committing, and pushing my "mgmt01/README.md" file

* Made a directory named "mgmt01" inside my repository
* That directory contains a README.md file saying "hostname"

### **Deliverable 4.  Re-commit with the comment, “oops”, and push.  Provide a screenshot similar to the one below**

<img width="522" alt="image" src="https://github.com/user-attachments/assets/0b3ffcdd-17a2-406b-9360-3340a02a3ded" />

Corrected the README.md file to display the actual hostname of mgmt01 as well as committing the change with the message "oops:

Steps:

* Add the actual hostname into the README 
   * echo $(hostname) > README.md
* Check the file was updated correctly
   * cat README.md
* Stage the changes 
   * git add .
* Commit with the message "oops"
   * git commit -m "oops"
* Push the changes to your repository
   * git push

### **Deliverable 5.  Provide a screenshot similar to the one below, that shows README.md being pulled.**

<img width="520" alt="image" src="https://github.com/user-attachments/assets/2069d85d-ddd5-4631-96eb-d50c4479df8f" />

Shows that the README.md file was pulled on docker01 after making changes on mgmt01 and pushing them to github

### **Deliverable 6.  Provide a screenshot that shows your submitted secure-ssh.sh file**

<img width="711" alt="image" src="https://github.com/user-attachments/assets/d2e088d8-7aff-48bb-8564-3e67a4b88067" />

Shows the secure-ssh.sh file in your github repository after creating it and add-commit-pushing it

### **Deliverable 7. Provide a screenshot similar to the one below that shows your public key on github.**

<img width="739" alt="image" src="https://github.com/user-attachments/assets/489065b2-8fc6-47db-a0cc-fd8c5659114e" />

My uploaded public RSA key in my GitHub repository


### **Deliverable 8.  Provide a screenshot, showing the passwordless login.**

<img width="568" alt="image" src="https://github.com/user-attachments/assets/b3efa086-2a3f-4958-8b81-7100b6240085" />

Shows a passwordless login from web01 to docker01

### **Deliverable 9.  Cat the script syntax, show a test running of your script on docker01, and the passwordless ssh login from web01 (similar to the one above).**

<img width="601" alt="image" src="https://github.com/user-attachments/assets/0ad2c6a4-ea69-4977-a6ae-d56ef3317ef1" />

* Forgot to take a screenshot for this step but here is proof it worked properly

<img width="537" alt="image" src="https://github.com/user-attachments/assets/21306d03-22ff-4255-b574-29ff54f93bc6" />

<img width="593" alt="image" src="https://github.com/user-attachments/assets/b32dae8b-e0c7-43a4-a098-f138048e6479" />

Screenshots of the test running of my script on docker01, passwordless ssh login from web01 as well as the script syntax

### **Deliverable 10.  Provide a direct link to the updated secure-ssh.sh file on github.**

https://github.com/connor0329/Docker-Project/blob/main/linux/centos7/secure-ssh.sh

# Important Facts

### **What is Git and what are we using it for**

**What is Git**

* Git is a distributed control system that allows you to track changes in code, configuration files, and scripts 

**What we used Git for**

* Clone a Repository: Pulling an existing repository (https://github.com/connor0329/Docker-Project) from GitHub to local systems (docker01 and mgmt01)
* Organize and Store Config Files: Adding scripts, configurations, and documentation to my repository
* Version Control: Tracking changes and maintaining a history of modifications for security and auditing 
* Collaboration and Backup: Storing files on GitHub allows retrieval and restoration in case of local file deletion
* Sync Across Multiple Systems: Using "git pull" and "git push" to ensure changes made on one system (like web01) reflect on another system (docker01)

### **What is Git Clone**

**What is git clone**

* Git clone is used to create a local copy of a remote Git repository on your machine
   * Allows you to work on the repository, make changes, and push updates to GitHub

**How git clone works**

* git clone <repository-url>
   * This command downloads the entire repository from GitHub to your local system

**How its used in the lab**

* Cloning the repository on docker01
* Cloning the repository on mgmt01
* Cloning the repository on web01

### **What is Add**

* Git add stages changes (new or modified files) before committing them to your local git repository

**What git add does**

* Moves new or modified files from the working directory to the staging areA
* The files are not yet committed; they are just prepared for the next commit

**What happens after git add**

* The changes are staged but not yet saved permanently
* You need to commit the changes with "git commit"

### **What is Commit**

* In Git, a commit is a snapshot of your changes that you save to the local repository 
   * It's like taking a checkpoint in your work
   * Once you commit, Git records the state of your files at the moment

***How commit works in the lab*

* You make the changes (create a new file, modify a script)
* You stage the changes using git add
* You commit the changes using "git commit -m "meesgae"

### **What is Push**

* Git push is the process of uploading your local changes to the remote GitHub repository so they are stored online and accessible from other machines

**Git Push in the lab**

* After you add files (git add) and commit changes (git commit), you use "git push: to send these changes to GitHub

### **What is staging**

* In Git, staging is the process of preparing files for a commit
   * It allows you to select which changes, you want to include in the next commit while leaving other changes uncommitted

**How staging works in the lab**

* When you make changes to files (README.md or secure-ssh.sh), they are untracked or modified
* You need to stage them before committing so Git knows which changes to include in the next snapshot

### **What is Github CLI**

* GitHub CLI (gh( is a command line tool that allows you to interact with GitHub directly from your terminal
   * Instead of using the GitHub web interface or a broswer, you can manage repositories, issues, pull requests and more
 
### **What is an Authentication Token**

* An authentication token refers to a credential used to authenticate and authorize access to a system or service without needing to enter a password manually
   * Since GitHub no longer supports password authentication over HTTPS, you need to use a Personal Access Token (PAT) instead of your password when pushing changes to a remote repository

### **What is Git Checkout**

* git checkout is used to restore deleted or modified files from your repository

**How it works in the lab**

* In deliverable 2 your are asked to:
   * 1. Delete the README.md file from your local repository (dokcer01)
   * 2. Use "git checkout to restore it without downloading a fresh copy from GitHub

### **What is Git Pull**

* Git pull is the process of fetching and integrating the latest changes from your remote GitHub repository into your local repository
   * Ensure the local repository on "docker01" stays synchronized with the latest updates pushed from mgmt01 or web01

**How its used in the lab**

* 1. You modify your repo on mgmt01 (add a new file, edit README.md)
* 2. You commit and push the changes to GitHub
* 3. Now Docker is out of sync because it doesn't have the latest changes
* 4. To fix this you run a "git pull" on docker01
   * This downloads the latest changes 
   * Then, it merges them into the local repository

### **What are the directories and shell script for created on web01**

*

### **What is the RSA key pair for**

### **What is the sys265 user for**

# How the script works

# Code