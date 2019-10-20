An internet gateway serves two purposes: to provide a target in your VPC route tables for internet-routable traffic, and to perform network address translation (NAT) for instances that have been assigned public IPv4 addresses. 

To create a new Internet Gateway go to AWS Console > Services > VPC. On the left menu bar select Internet Gateways.
![](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-internetgateway.PNG)

Click on "Create internet gateway" and you will be taken to the screen below. Give your new Int. Gateway a name.
![](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-createigw.png)

Click on next and it should tell you that it was created. Click on Close to be redirected back to the list of all the Int. Gateways. You should see that your Int. Gateway was created here. 
![](https://raw.githubusercontent.com/ronthedistance/DowntimeRus/master/Images/project0-newigw.png)

It will say detached when you first create it. You must associate a routing table with it in order to attach a Internet Gateway. See wiki section on routing tables.