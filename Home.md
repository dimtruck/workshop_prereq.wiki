# QE Tech Talks CI/CD Workshop

### Pre-pre requisites:

For this workshop you will need:

- Github account
- Rackspace account
- Machine with administrative access (or a VM)

## Installation

### Mac

1. Install VirtualEnv (https://virtualenv.pypa.io/en/latest/installation.html)

(If you want to use Vagrant instead of Cloud Servers)

2. Install Virtualbox (http://download.virtualbox.org/virtualbox/4.3.22/VirtualBox-4.3.22-98236-OSX.dmg)
3. Install Vagrant (https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2.dmg)

### Windows

**Quick note**: you may not have administrator access to install these tools.  If you aren't able to, you will have to spin up a cloud virtual machine (can be a Windows vm) and install everything there:

1. Install VirtualEnv (https://virtualenv.pypa.io/en/latest/installation.html)

(If you want to use Vagrant instead of Cloud Servers)

2. Install Virtualbox (http://download.virtualbox.org/virtualbox/4.3.22/VirtualBox-4.3.22-98236-Win.exe)
3. Install Vagrant (https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2.msi)

### Linux

1. Install VirtualEnv (https://virtualenv.pypa.io/en/latest/installation.html)

(If you want to use Vagrant instead of Cloud Servers)

2. Install Virtualbox (https://www.virtualbox.org/wiki/Linux_Downloads)
3. Install Vagrant (https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2_x86_64.deb or https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2_x86_64.rpm)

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

3. Create `.raxpub` file in the ansible directory with your credentials in the following format:
````
[rackspace_cloud]
username = my_username
api_key = 01234567890abcdef 
````

4. Update ansible/group_vars/all file creds_path key to `.raxpub` file's path.


### Install Jenkins environment

1. Create ssh key pair for this workshop (please don't forget to remove it after done or secure your workshop environment!)

`cd ansible && ssh-keygen -t rsa -N "" -f workshop.key && cd ..`

2. Spin up the environment. Note that you'll need to edit creds_path in the following command.

```
export ANSIBLE_FORCE_COLOR=true
export ANSIBLE_HOST_KEY_CHECKING=false
export ANSIBLE_SSH_ARGS='\
-o UserKnownHostsFile=/dev/null \
-o ControlMaster=auto \
-o ControlPersist=60s \
-o PubkeyAuthentication=yes'
export RAX_CREDS_FILE=ansible/.raxpub

ansible-playbook ansible/cleanup_cloud.yml --inventory ansible/inventory/cloudserver --extra-vars "creds_path=/path/to/your/ansible/.raxpub" && ansible-playbook ansible/cloudserver.yml --inventory ansible/inventory/cloudserver --extra-vars "creds_path=/path/to/your/ansible/.raxpub"
```

Your output should be something like this:

```
    "msg": "ssh root@23.253.226.217 with password abcdefg"
}

TASK: [jenkins_output | show Jenkins] ***************************************** 
ok: [127.0.0.1] => {
    "var": {
        "jenkins_load_balancer.balancer.virtual_ips[0].address": "104.239.245.95"
    }
}

TASK: [jenkins_output | show Sonar] ******************************************* 
ok: [127.0.0.1] => {
    "var": {
        "sonar_load_balancer.balancer.virtual_ips[0].address": "104.130.254.66"
    }
}

TASK: [jenkins_output | show Gerrit] ****************************************** 
ok: [127.0.0.1] => {
    "var": {
        "gerrit_load_balancer.balancer.virtual_ips[0].address": "104.130.255.32"
    }
}

PLAY RECAP ******************************************************************** 
127.0.0.1                  : ok=15   changed=7    unreachable=0    failed=0   
jenkins1                   : ok=40   changed=36   unreachable=0    failed=0   
```

#### Troubleshooting

If you got the following error, you'll need to install sshpass on your computer:
```
fatal: [jenkins1] => to use the 'ssh' connection type with passwords, you must install the sshpass program
```

```
cd ~/Downloads
curl -O -L http://downloads.sourceforge.net/project/sshpass/sshpass/1.05/sshpass-1.05.tar.gz
tar xvzf sshpass-1.05.tar.gz
cd sshpass-1.05
./configure
make
sudo make install
```

If you get the following error, it means that docker registry cannot be reached.  This happens frequently.  

```
Error pulling image (latest) from larrycai/gerrit, Get https://registry-1.docker.io/v1/images/0baf5c828bac0fb6284fd43bcb3be1626eb399491aa7801bb4618739cc3923ce/ancestry: dial tcp: lookup registry-1.docker.io on 72.3.128.241:53: no such host
```

Just run the following playbook to clean up and rerun the previous playbook again.

```
export ANSIBLE_FORCE_COLOR=true
export ANSIBLE_HOST_KEY_CHECKING=false
export ANSIBLE_SSH_ARGS='\
-o UserKnownHostsFile=/dev/null \
-o ControlMaster=auto \
-o ControlPersist=60s \
-o PubkeyAuthentication=yes'
export RAX_CREDS_FILE=ansible/.raxpub

ansible-playbook ansible/cleanup_cloud.yml --inventory ansible/inventory/cloudserver --extra-vars "creds_path=/path/to/your/ansible/.raxpub"
```
#### Vagrant (Alternative to Rackspace VM -- not recommended)

If you would rather run this workshop locally instead of using Rackspace Cloud, you can use vagrant to spin up the required services. However, this is not recommended.

1. Spin up vagrant
```
vagrant up
```

## Gerrit and Jenkins Setup
### Repositories

Fork the following repositories:

* https://github.com/dimtruck/workshop_demo
* https://github.com/dimtruck/workshop_deployment
* https://github.com/dimtruck/workshop_build

### Set up Gerrit with your public key

1. Navigate to http://YOUR_GERRIT_IP and create a new user
2. Register your email address, a unique user name, and copy your public ssh key you generated earlier.
![](https://github.com/Rax-io-CI-CD/raxio_prereqs/blob/master/images/gerrit_image.png)
3. Register your project with workshop_demo project

### Install git-review

1. Navigate to http://docs.openstack.org/infra/manual/developers.html#installing-git-review

### Update "OpenStack" deploy key

1. Add your ssh public key to your forked repository. This is under Settings -> Deploy Keys on the right side of your repository.
2. Add your <JENKINS IP>/ghprbhook/ to Webhooks with set individual events to Pull Requests and Issue Comments 

### Update Jenkins github pull request builder in Jenkins

Navigate to Manage Jenkins -> Configure System

Under "GitHub Pull Request Builder" click on "Advanced" button and enter your jenkins IP address in "Published Jenkins URL" text input.

### Update deployments repository

Update public key in deploy.yml to point to your sso public key instead of jenkins public key if you're behind a VPN.  You will also want to add your sso public key to Github

## Clean Up 

When you want to delete the created servers and load balancers after the workshop, you can remove them manually through the Cloud Control Panel or by running the following command:
```
export ANSIBLE_FORCE_COLOR=true
export ANSIBLE_HOST_KEY_CHECKING=false
export ANSIBLE_SSH_ARGS='\
-o UserKnownHostsFile=/dev/null \
-o ControlMaster=auto \
-o ControlPersist=60s \
-o PubkeyAuthentication=yes'
export RAX_CREDS_FILE=ansible/.raxpub

ansible-playbook ansible/cleanup_cloud.yml --inventory ansible/inventory/cloudserver --extra-vars "creds_path=/path/to/your/ansible/.raxpub"
```
