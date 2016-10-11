# What is AWS?
Amazon Web Services (AWS) is a server hosting service where users can create and run servers for Cloud based computing.

##Step 1- Getting Started
To start things off, you need to create an account at [aws.amazon.com](https://aws.amazon.com/). It is free to create your account, but you will need to enter in your billing address and a credit card to continue.

##Step 2- EC2
After logging in, use the Services drop down menu in the top left hand corner of the screen to view all of the services that AWS has to offer. We will be using the Elastic Compute Cloud (EC2) to create our new server. EC2 can either be found in the the "All AWS Services" tab or "Compute" tab in the Services drop down menu.

##Step 3- Creating an Instance
On the EC2 dashboard, click the blue "Launch Instance" button that is located in the middle of the screen. Now we must select an Amazon Machine Image (AMI),which contains the software configuration needed to launch your instance. 

##Step 4- Selecting an AMI
On the left side of the screen, Select "Community AMIs" and use the search bar to find the newest version of Ubuntu.

##Step 5- Instance Type
After selecting the Ubuntu AMI, you need to select the instance type. We'll be using the t2.mirco server since it's included with the free account.

##Step 6- Configuring the Instance
Leave the number of instances at 1 and leave the rest of the settings set to their defaults. 

##Step 7- Storage
Next, you need to select the amount of storage for the server to have. Free users can use up to 30GB of memory. We generally use 4GB to 8GB for a small server.

##Step 8- Tagging Your Server
The tags that are used on our servers are key-value pair, so we set the key to name and the value to the name of our server. EX. Key = name. Value = 20161004 WebServerExample.

##Step-9 Creating a Security Group
A security group is a set of firewall rules for your server.You can either create a new security group for your server or you can choose an existing one.

For creating a new security group, you need to have a HTTP type rule that is set to port 80 and the source is set to anywhere. Also, you must have a an SSH type rule that is set to port 22 and the source must be set to your IP address so you can access your server through PuTTY. 

Here is a photo of a basic security setup that we used for a t2.medium server we set up in class.

To Be Continued....


