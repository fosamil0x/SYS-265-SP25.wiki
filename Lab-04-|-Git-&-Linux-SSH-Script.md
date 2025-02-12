# Lab 04 | Git & Linux SSH Script
### Work Summary
This lab involved using git to push and pull content to/from my github using Git. I see Git being a super useful tool for getting things around in my virtualized environment. For example, I was able to push a script that allows for a password-less SSH connection between linux hosts using RSA keys. More on that later, but overall I am excited to start using Git. Additionally, this lab involved generating RSA keys to allow for password-less SSH connections. This allows for secure and quick connections from one host to another. 

### Git - Common Commands
1. git clone - This is used for cloning an existing repo from Github. This is similar to pulling, and it allows us to later push things to this repo.
2. git add {file name or . for everything} - This is used to add the changes that were made to the repo. 
3. git commit -m "Message" - This is to commit the changes from git add with a message to your repo. 
4. git pull - This is to pull the updated version of the repo on a machine that has the repo. This is useful for when the same repo is cloned on multiple machines and you commit changes from one of them that need to be accessible on another machine.

### Git - Tokens
* Something that I needed for this lab was to create tokens. This can be done by going to Settings > Developer Settings > Personal access tokens > Generate new token (classic). This also shows you where current tokens are. I had to use these tokens in order to commit changes.

### secure-ssh.sh
* As I mentioned before, I created a bash script that allows for password-less SSH connections for my environment. That script can be found [here](https://github.com/fosamil0x/SYS-265-SP25/blob/main/linux/centos7/secure-ssh.sh).
* The way that I used this script is by running ./secure-ssh.sh (new_username) on docker01-luc and then SSH into the new user from web01-luc to docker01-luc