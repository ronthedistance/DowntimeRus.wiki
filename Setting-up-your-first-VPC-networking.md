Amazon Virtual Private Cloud (Amazon VPC) enables you to launch AWS resources into a virtual network that you've defined. 

The VPC requires an elastic IP address in order to link to establish it's NAT gateway.
Head to: https://us-west-2.console.aws.amazon.com/vpc
and find the elastic IP section below:

![image](https://user-images.githubusercontent.com/20525440/67154410-0b0c4f00-f2b1-11e9-906d-fc0197f86780.png)

Clicking the "Allocate New Address" found at the top allows you to obtain or create an elastic IP for your VPC instance.

![image](https://user-images.githubusercontent.com/20525440/67154588-c8984180-f2b3-11e9-9976-7cb12f1396f0.png)

For our purposes, it is fine to simple Allocate one from the Amazon pool.
___
Creating the actual VPC starts by going back to the root of the VPC Module, again found at:

```https://us-west-2.console.aws.amazon.com/vpc```
![image](https://user-images.githubusercontent.com/20525440/67154680-b3bcad80-f2b5-11e9-8f12-d9be4cf20fbe.png)

Click on "Launch VPC Wizard"

![image](https://user-images.githubusercontent.com/20525440/67150655-28202e00-f26f-11e9-8f4c-f9be9b2a629e.png)

You can now select a VPC configuration, which decides how to subnet your network. For the purposes of this project, we selected one public and one private.

![image](https://user-images.githubusercontent.com/20525440/67155002-c1286680-f2ba-11e9-829c-f0eadb355513.png)

This calls us to remember how properly subnet an IP range.For our purposes, we will input a CIDR of 10.0.0.0/22 for the public subnets (1024 hosts) and a CIDR of 10.0.0.0/20 for the private subnets (2096 hosts).
___

![image](https://user-images.githubusercontent.com/20525440/67150657-3a9a6780-f26f-11e9-8da4-453632af349d.png)

The image shown above shows current subnets. Creation of additional subnets will be it's own guide.

![image](https://user-images.githubusercontent.com/20525440/67150658-438b3900-f26f-11e9-8518-75657e2b986b.png)
