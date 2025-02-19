# Lab 05 | Automation and Ansible
### Work Summary
This lab involved using Ansible and SSH keys to run different Ansible playbooks on various hosts. I was able to install different apps like Firefox, 7zip, Notepad++ on Windows and nginx and Webmin on Linux. This was all possible with Ansible and SSH configurations.


### Installing Ansible on the Controller
* installing Ansible was simple enough; I used the following command to install it and the other necessary items for this lab. 
1. `sudo apt install ansible sshpass python3-paramiko`

### SSH Stuff
* Before playing with Ansible, I had to configure the controller and two ansible boxes to allow for password-less SSH connections. I did this by generating an RSA key using the following commands and steps:
1. Create a sudoers.d file for deployer, the main account for the lab.
![image](https://github.com/user-attachments/assets/254f618a-879f-4cb8-b873-4174ce9dacef)
* This is what allows for passwordless connections.
2. Generate the key as deployer on controller using `ssh keygen`
3. Copy the key to ansible1 and ansible2 using ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansibleX
4. Start the ssh agent with `eval $(ssh-agent)`
5. Add time so you don't need a password for a while using `ssh-add -t 14400`
* Now you can ssh into deployer@ansibleX from controller without a password!

### Prepping hosts for automation
* I used a directory structure of /home/deployer/ansible/roles. This will come in handy later.
* in the ansible directory, I made a file called inventory.txt. This allows us to specify what hosts are and how they are categorized. The following screenshot is what mine looks like at the end of the lab:
![image](https://github.com/user-attachments/assets/cdf00e5b-4034-423d-8692-5e2a56968b57)
* This shows that I have boxes with categories like nginx, webmin, and windows. This allows me to specify what hosts I want to interact with when I'm using Ansible.

### Ansible configs and playbooks
* See [here](https://github.com/fosamil0x/SYS-265-SP25/tree/main/controller-luc) for config files and the file structure that I used. This has all of the configs and work that I used for this lab :)