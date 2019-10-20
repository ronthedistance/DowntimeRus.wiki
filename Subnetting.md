![image](https://user-images.githubusercontent.com/20525440/67155102-54fb3200-f2bd-11e9-953b-3dff5602d8a8.png)

The creation of subnets starts at visiting the Subnets module in the VPC dashboard at ``` https://us-west-2.console.aws.amazon.com/vpc/ ``` shown above.

![image](https://user-images.githubusercontent.com/20525440/67150667-79c8b880-f26f-11e9-92cd-354c453093dd.png)

Click the create subnet button at the top left, shown in royal blue in the image above.

![image](https://user-images.githubusercontent.com/20525440/67150672-83eab700-f26f-11e9-9ef3-b6716e803c30.png)

Creation of a subnet requires the VPC id that you are trying to attach to (see: https://github.com/ronthedistance/DowntimeRus/wiki/Setting-up-your-first-VPC-networking). 
The drop down menu allows you to specify this without the need for typing it out.
Selecting your VPC will allow automatically populate the VPC CIDR and Status page.
"Availability zone" refers to the region in AWS which the VPC will take hold in. For the purposes of the project, each subnet resides within a different availability zone.

![image](https://user-images.githubusercontent.com/20525440/67150679-9e249500-f26f-11e9-9dc1-de6e6ea0971d.png)
The image above shows the additional details that are shown upon clicking on your subnet.
The tab we are interested in is the "route table".
Here we are able to set aside the available routing within your subnets.
The route table shown here states an ability to route  to both the local /16 network, and to public internet. 
Note that for the second open gateway, the target is "igw-00f0b78da959ce3af". This is the internet gateway which we use to reach outside of our AWS network.

