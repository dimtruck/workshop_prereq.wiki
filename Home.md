# QE Tech Talks CI/CD Workshop

### Pre-pre requisites:

For this workshop you will need:

- Github account
- Rackspace account
- Machine with administrative access (or a VM)

## Installation

### Mac

1. Install Virtualbox (http://download.virtualbox.org/virtualbox/4.3.22/VirtualBox-4.3.22-98236-OSX.dmg)
2. Install Vagrant (https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2.dmg)
3. Install VirtualEnv (https://virtualenv.pypa.io/en/latest/installation.html)

### Windows

**Quick note**: you may not have administrator access to install these tools.  If you aren't able to, you will have to spin up a cloud virtual machine (can be a Windows vm) and install everything there:

1. Install Virtualbox (http://download.virtualbox.org/virtualbox/4.3.22/VirtualBox-4.3.22-98236-Win.exe)
2. Install Vagrant (https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2.msi)
3. Install VirtualEnv (https://virtualenv.pypa.io/en/latest/installation.html)

### Linux

1. Install Virtualbox (https://www.virtualbox.org/wiki/Linux_Downloads)
2. Install Vagrant (https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2_x86_64.deb or https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2_x86_64.rpm)
3. Install VirtualEnv (https://virtualenv.pypa.io/en/latest/installation.html)

### Ansible

We are able to spin up a CI/CD environment in both Vagrant (locally) or a Rackspace VM.  It's up to you which path you want to choose, but we prefer to go VM route.  To install ansible:

1.  Set up your virtual environment
```
virtualenv .
. bin/activate
```

2. Install ansible 
```
git clone https://github.com/dimtruck/workshop_prereq workshop_prereq
cd workshop_prereq
pip install -r ansible-requirements.txt
```

### Vagrant 

1. Create raxpub file in the ansible directory with your credentials in the following format:

    ````
    [rackspace_cloud]
    username = my_username
    api_key = 01234567890abcdef 
    ````

2. Spin up vagrant
```
vagrant up
```

## Repositories

Fork the following repositories:

* https://github.com/Rax-io-CI-CD/raxio-cd-demo
* https://github.com/Rax-io-CI-CD/raxio_deployment
* https://github.com/Rax-io-CI-CD/Rax-io-build

## Spin up Vagrant

4. Set up Rackspace cloud account (if you're coming to RAX.IO, the nodes we will create will not go over your allotted budget) (https://cart.rackspace.com/cloud/)
5. Clone this repository.
6. Set up the Jenkins jobs data with your GitHub username using the following commands:

    ````
     cd raxio_prereqs/src/autocreator/jobs/raxio_jobs_data
     sed -i '' -e 's/dimtruck/<your GitHub username>/g' *.yml
    ````

7. Create raxpub file in the raxio_prereqs/src directory with your credentials in the following format:

    ````
    [rackspace_cloud]
    username = my_username
    api_key = 01234567890abcdef 
    ````

8. Run `vagrant up`

### Set up public proxy for Jenkins and github

1. Download and install ngrok. https://ngrok.com/download
2. Run it and point to localhost:8000 (The port mapping on host machine): ./ngrok localhost:8000

### Set up Jenkins private key

1. Log into vagrant `vagrant ssh`
2. Log in as jenkins user `sudo su jenkins`
3. Create jenkins private key `ssh-keygen -t rsa` (you don't need a password and save everything as default)
4. Create the file /var/lib/jenkins/.ssh/config and add:
    ````
     Host github.com
       HostName github.com
       User git
       IdentityFile /var/lib/jenkins/.ssh/id_rsa
       StrictHostKeyChecking no
       UserKnownHostsFile=/dev/null

    Host raxio2015-gerrit.dimitryushakov.com
      HostName raxio2015-gerrit.dimitryushakov.com
      User git
      IdentityFile /var/lib/jenkins/.ssh/id_rsa
      StrictHostKeyChecking no
      UserKnownHostsFile=/dev/null

    # you need bastion if on vpn
    Host bastion
      Hostname cbast.dfw1.rackspace.com
      ProxyCommand none
      User <SSO>
      IdentityFile /var/lib/jenkins/.ssh/<SSO RSA>
      ControlMaster auto
      ForwardAgent yes
      ControlPath ~/.ssh/master-%r@%h:%p

    # you need bastion if on vpn
    Host !bastion !github.com !raxio2015-gerrit.dimitryushakov.com *
      CheckHostIP no
      ProxyCommand ssh -q -W %h:%p <SSO>@bastion
      ForwardAgent no
      GSSAPIAuthentication no
      VerifyHostKeyDNS no
      HashKnownHosts no
      TCPKeepAlive yes
      ServerAliveInterval 300
    ````
5. Copy your public key (it's in `/var/lib/jenkins/.ssh/id_rsa.pub`) for the next step.


### Set up Gerrit with your public key

1. Navigate to http://raxio2015-gerrit.dimitryushakov.com and create a new user
2. Register your email address, a unique user name, and copy your ssh key you generated for Jenkins user.
![](https://github.com/Rax-io-CI-CD/raxio_prereqs/blob/master/images/gerrit_image.png)
3. Register your project with raxio-cd-demo project

### Install git-review

1. Navigate to http://docs.openstack.org/infra/manual/developers.html#installing-git-review

### Update "OpenStack" deploy key

1. Add your public key to your forked repository. This is under Settings -> Deploy Keys on the right side of your repository.
2. Add your <ngrok url>/ghprbhook/ to Webhooks with set individual events to Pull Requests and Issue Comments 

### Update deployments repository

Update public key in deploy.yml to point to your sso public key instead of jenkins public key if you're behind a VPN.  You will also want to add your sso public key to Github
