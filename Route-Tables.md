A route table contains a set of rules that are used to determine where network traffic from your subnet is directed. 

To create a route table head over to the AWS Console and click on Services > VPC. On the bar on the left click on Route Tables. Click on "Create route table"
![image](https://user-images.githubusercontent.com/20525440/67150686-b8f70980-f26f-11e9-9411-ea498ff1daa0.png)

You are shown the page below. Give your route table a name and select the VPC. Click Next. It will show that your new route table was created.
![image](https://user-images.githubusercontent.com/20525440/67150688-c0b6ae00-f26f-11e9-94a5-0ec07037473b.png)

Head back to the list of route tables and select the one you just created. On the details window below you will see multiple tables. Click on Routes. Here you will be able to view and edit routes within the new route table you created.
![image](https://user-images.githubusercontent.com/20525440/67150690-d035f700-f26f-11e9-9b4a-fc0675cd1f94.png)

![image](https://user-images.githubusercontent.com/20525440/67155502-cb9c2d80-f2c5-11e9-82f3-39f7786c166c.png)
in the "edit routes" section for route tables, we connect 0.0.0.0/0 (all available IPs) to the targeted internet gateway in order to allow traffic from the outside internet into our network.
