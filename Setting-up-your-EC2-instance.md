On AWS Console click on EC2 under the services tab. From there click on Launch instance.
![Launch Instance Button](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-launchinstance.png?token=AM7WGGZUPHSTROMO723U6EC5VNT4E)

On the next page, select the image you would like to use for your EC2 instance.
![Choose Image](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-chooseimage.PNG?token=AM7WGG7CQ25UZYPCZKQQV3C5VNUI4)

Choose instance type. Since we are poor, select free tier eligible. Then click on configure instance details.
![Instance Type](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-chooseinstancetype.PNG?token=AM7WGGY73FL47NZC7B7S6YC5VNUTM)

Follow the settings below then click next twice.
![Details](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-configureinstance.PNG?token=AM7WGGYMO3N4WF5BKPFCUWS5VN2IE)

On the Add Tags page create a new key with the name "Name" with a value of whatever you want to name your EC2.
![Tags](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-addtags.PNG?token=AM7WGG4QTHVYP4EJQODIOUK5VN2QY)

On the Security Group page click on "Select Existing Security Group" and choose "launch-wizard-2"
![Security Group](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-SecGroup.PNG?token=AM7WGG7BGVJ4JMPHS5LOQQ25VN2ZU)

Then click Review and Launch. Your new EC2 instance will take a few minutes to set up.