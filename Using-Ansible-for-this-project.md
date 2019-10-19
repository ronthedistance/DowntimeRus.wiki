Taking the easy route, Ansible would be installed on your instance beforehand, check which Ansible verion with 
`ansible --version`

This means our host will be `localhost` and the beginning of the file should look like this:
```
---
- hosts: localhost
  tasks:
```
##### Step 1: Figuring out what to install for LAMP (per OS) 
Since we are doing a LAMP server for Ubuntu (and Centos 7), we need Apache, MySQL and PHP and the associated packages needed to run the webserver. Remember that there are different versions of packages for each distro. 

***Note**: that this was done all in 1 file, but if you already know what Linux distro (between Ubuntu and Centos) then you do not have to copy the code for the other distro*

So for Centos (RedHat), we need `epel-release` and `yum-utils` before we can install some packages 
```
- name: get epel-release for php
    become: yes
    yum: pkg=epel-release state=latest
    when: ansible_os_family == "RedHat"
  - name: get yum-utils
    become: yes
    yum: pkg=yum-utils state=latest
    when: ansible_os_family == "RedHat"
```
***Note**: because this was done in 1 file, we have to specify which OS family so the playbook doesn't get into errors when running some tasks, and like above if you do not plan on doing both, you do not need the* `when: ansible_os_family == "<OS>"`

<!---
![ansible1](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible1.png?raw=true)
![ansible2](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible2.png?raw=true)
![ansible3](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible3.png?raw=true)
![ansible4](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible4.png?raw=true)
![ansible5](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible5.png?raw=true)
--->
Step : Using the playbook

Since this will be done on the EC2 instance, Ansible will already be downloaded. So to run this instance use 
```
sudo ansible-playbook --connection=localhost <playbook>.yml
```
