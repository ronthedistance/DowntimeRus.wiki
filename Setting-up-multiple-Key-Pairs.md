On AWS Console click on EC2 under the services tab. From there click on Key Pairs.
![AWS Console](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-awsconsolekeypairs.PNG?token=AM7WGG4OC2DPVOEHQAZ7SUK5WPMUQ) 

On the Key Pairs page, click on Create Key Pair. 
![Create Key Pair](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-keypairspage.PNG?token=AM7WGGYJAFSB56A24YOXMAS5WPMVK)

A small window will pop up on your screen. Name your key anything and click on Create.
![Key Name](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-createkey.PNG?token=AM7WGG3UCUTI2CG42WOY4RK5WPMV6)

Another window will pop up to download your key pem file. 
![download key](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-savekey.PNG?token=AM7WGGYWZG77HHBVVWEE5BC5WPMWQ)

Using PuttyGen, load the pem file and copy the public key in the "Public Key for pasting into OpenSSH authorized_keys file:"
![Putty Gen](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-puttygenpubkey.PNG?token=AM7WGG56WSNLA3PCMVXVJH25WPMXG)

SSH into your ec2 instance and navigate to ```/home/<user>/.ssh/authorized_keys``` file and append your public key into the file using the same format that is already existing in the file.
