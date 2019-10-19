Step 1: Figure out what is needed per OS

Since we are doing a LAMP server for Ubuntu (and Centos 7), we need Apache, MySQL and PHP and the associated packages needed to run the webserver.
![ansible1](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible1.png?raw=true)
![ansible2](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible2.png?raw=true)
![ansible3](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible3.png?raw=true)
![ansible4](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible4.png?raw=true)
![ansible5](https://github.com/ronthedistance/DowntimeRus/blob/master/Images/Project0-Ansible5.png?raw=true)

Step : Using the playbook

Since this will be done on the EC2 instance, Ansible will already be downloaded. So to run this instance use 
```
sudo ansible-playbook --connection=localhost <playbook>.yml
```
