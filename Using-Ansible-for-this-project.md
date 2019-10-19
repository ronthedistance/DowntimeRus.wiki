Step 1: Figure out what is needed per OS

Since we are doing a LAMP server for Ubuntu (and Centos 7), we need Apache, MySQL and PHP and the associated packages needed to run the webserver.

Step : Using the playbook

Since this will be done on the EC2 instance, Ansible will already be downloaded. So to run this instance use 
```
sudo ansible-playbook --connection=localhost <playbook>.yml
```
