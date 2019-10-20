Taking the easy route, Ansible would be installed on your instance beforehand, check which Ansible verion with 
`ansible --version`

This means our host will be `localhost` and the beginning of the file should look like this:
```YAML
---
- hosts: localhost
  tasks:
```
#### Step 1: Figuring out what to install for LAMP (per OS) 
Since we are doing a LAMP server for Ubuntu (and Centos 7), we need Apache, MySQL and PHP and the associated packages needed to run the webserver. Remember that there are different versions of packages for each distro. 

***Note**: that this was done all in 1 file, but if you already know what Linux distro (between Ubuntu and Centos) then you do not have to copy the code for the other distro*

So for Centos (RedHat), we need `epel-release` and `yum-utils` before we can install some packages 
```YAML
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

#### Step 1A: Resolving the timezone

When installing PHP normally, it has a section where it requires a user input of where they are located in the world. Because we are automating that, we have to initialize it (preferably before installing other packages)

To do this, we copy the `zoneinfo` information into the `timezone` directory (since we are in US West Coast, our code shows the path for that, edit to your location)
```YAML
- name: resolve timezone 
    become: yes
    copy:
      src: /usr/share/zoneinfo/US/Pacific
      dest: /etc/localtime
      when: ansible_os_family == "RedHat"
```
***Note**: This seems to be done automatically in Ubuntu (Debian), so skip this if you are running Ubuntu*

#### Step 1B: Installing packages for each OS 
Next we will install the packages needed in a LAMP webserver for Centos 7 and some extras 
- **A** (httpd)
- **M** (mariadb)
- **P** (PHP and all related modules)
- Extra packages that could come in handy (curl, git, sed, zip, mod_ssl)
```YAML
- name: install all needed packages (for RedHat)
    become: yes
    yum: pkg={{ item }} state=latest
    with_items:
    - curl
    - git
    - httpd
    - mariadb
    - sed
    - zip
    - php
    - php-mysql
    - php-mbstring
    - php-cli
    - php-curl
    - php-gd
    - php-xml
    - mod_ssl #ssl stuff
    when: ansible_os_family == "RedHat"
```

So far we showed Centos but if you are using Ubuntu (Debian), we will install the similar equivalent packages for a LAMP webserver and some extras
- **A** (apache2)
- **M** (mysql-client)
- **P** (PHP and all related modules)
- Extra packages that could come in handy (curl, git, sed, zip)
```YAML
- name: install all needed packages (for Debian)
    become: yes
    apt: pkg={{ item }} state=latest
    with_items:
    - apache2
    - curl
    - git
    - mysql-client
    - sed
    - zip
    - libapache2-mod-php
    - php
    - php-mysql
    - php-mbstring
    - php-cli
    - php-curl
    - php-gd
    - php-xml
    when: ansible_os_family == "Debian"
```
Perfect, now we have the basic packages for each respective OS

#### Step 2: Enabling TLS/SSL on each OS

So because the webserver natively looks on port 80, and HTTPS looks on port 443, so we need to edit some .conf files to force it to look at port 443. If you recall, one of the extra packages we installed for Centos was `mod_ssl`. I found how to do  this after a quick google search, which is this [guide](http://dev.antoinesolutions.com/apache-server/mod_ssl). However because we are using Ansible, we have to make it so automatically edits the `ssl.conf` file. I use `lineinfile` to place a line after a specific comment and use `replace` to comment out a part of the .conf file.
```YAML
- name: enable ssl through ssl.conf part 1 (RedHat)
    become: yes
    lineinfile:
      path: /etc/httpd/conf.d/ssl.conf
      insertbefore: '## SSL Virtual Host Content'
      line: NameVirtualHost *:443
    when: ansible_os_family == "RedHat"
  - name: enable ssl through ssl.conf part 2 (RedHat)
    become: yes
    replace:
      path: /etc/httpd/conf.d/ssl.conf
      regexp: "<VirtualHost _default_:443>"
      replace: "#<VirtualHost _default_:443>"
    when: ansible_os_family == "RedHat"
``` 
For the Ubuntu (Debian), using this handy [link](https://help.ubuntu.com/lts/serverguide/httpd.html) you can see the mod_ssl package is already installed with the apache2-common package but needs to be enabled. However to enable it for the apache2 for HTTPS we run a different command. For Ansible, we use the `command` option to run it. 
```YAML
- name: enable ssl through mod_ssl part 1 (Debian)
    become: yes
    command: a2enmod ssl
    when: ansible_os_family == "Debian"
  - name: enable ssl through mod_ssl part 2 (Debian)
    become: yes
    command: a2ensite default-ssl
    when: ansible_os_family == "Debian"
```
Shown in the article, you would need to provide your own certificate and private key after doing this. Because those are sensitive files, I recommend not hosting it in a public repo so we manually added those files ourselves instead of automating it.

#### Step 3: Cloning the static html page

To do this, one of our groupmates hosted an `index.html` file in her own repo and it is cloned and copied into the `/var/www/html` directory to be the main page of our webserver. 

***Note**: if you want a different index, or have one of your own, you would need to change the link to the repo that it is hosted in.**
```YAML
- name: clone index.html from our repo
    become: yes
    git: repo=https://github.com/cacaocat-syr/buntu.git dest=/var/www/html
```
This should automatically clone the files into the `/var/www/html` directory, feel free to `cd` over to check if they are there.

#### Step 4: (re)Starting Apache

So the final step is to make sure Apache/httpd is started after all of this is done. We do this by "restarting" it when it the instance is booted up. The code is the same for both Centos (RedHat) and Ubuntu (Debian)
```YAML
- name: start httpd on boot (RedHat)
    become: yes
    service:
      name: httpd
      state: started
    when: ansible_os_family == "RedHat"
  - name: start apache2 on boot (Debian)
    become: yes
    service:
      name: apache2
      state: started
    when: ansible_os_family == "Debian"
```
And voila, this playbook is done. I recommend running it through a [YAML syntax checker](https://onlineyamltools.com/validate-yaml) to make sure all the syntax is fine before deploying the playbook 

#### Step 5: Using the playbook

Since this will be done on the EC2 instance, Ansible will already be downloaded. So to run this instance use 
```
sudo ansible-playbook --connection=localhost <playbook>.yml
```
