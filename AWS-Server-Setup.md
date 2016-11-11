# What is AWS?
Amazon Web Services (AWS) is a server hosting service where users can create and run servers for Cloud based computing.

##Step 1- Getting Started
    >To start things off, you need to create an account at [aws.amazon.com](https://aws.amazon.com/). It is free to create your account, but you will need to enter in your billing address and a credit card to continue.

##Step 2- EC2
After logging in, use the Services drop down menu in the top left hand corner of the screen to view all of the services that AWS has to offer. We will be using the Elastic Compute Cloud (EC2) to create our new server. EC2 can either be found in the the "All AWS Services" tab or "Compute" tab in the Services drop down menu.


![EC2](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture10.PNG?raw=true)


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

##Step 9- Creating a Security Group
A security group is a set of firewall rules for your server.You can either create a new security group for your server or you can choose an existing one.

For creating a new security group, you need to have a HTTP type rule that is set to port 80 and the source is set to anywhere. Also, you must have a an SSH type rule that is set to port 22 and the source must be set to your IP address so you can access your server through PuTTY. 

Here is a photo of a basic security setup that we used for a t2.medium server we set up in class.


![Example Security Group](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture1.PNG?raw=true)


##Step 10- Review and Launch
Review all of the settings for your server, and click "Launch" when you are ready to move on. You will next encounter a prompt to select or create a new key pair for your server.


![New Key Prompt](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture%202.PNG?raw=true)


##Step 11- Creating a New Key Pair
Give your new key pair a name, and download the key pair file. Make sure to put this file somewhere safe, and easily obtainable for you. We have to be able to run our server through PuTTY so we must turn our key file into a file format that PuTTY will accept. Download and install [PuTTY Gen](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) for which ever operating system you are using so we can make that file transformation.

In PuTTY Gen, click "Load" to load an existing key file. Search for and select the key file you just downloaded. 


![PuTTY Gen](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture3.PNG?raw=true)


Make sure you change the type of files to search for to any type of file or you will not be able to locate the key file you downloaded from the AWS Website.


![File Search](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture4.PNG?raw=true)


Add a passphrase to your key, and save both the private key and public key somewhere that you will remember.


![PuTTY Gen Completed Key](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture5.PNG?raw=true)


##Step 12- Accessing Your Server
After creating your key, launch your server. In the "Instances" tab, copy the Public IP address for your instance to your clipboard.


![Instance Tab](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture6.PNG?raw=true)


Launch PuTTY and paste the IP address into the the "Host Name" bar. 


![PuTTY](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture7.PNG?raw=true)


Next, We have to add our newly made private key in order to access our server. Under the "SSH" tab on the left hand side, double-click on "Auth". In this section, we can browse for and select our new private key.


![SSH Authentication](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture8.PNG?raw=true)


After selecting your key, double-click on the session tab to go back to the basic options for PuTTY. Make sure to save the session settings before connecting to the server, so you can just load the session again when you come back. Click "Open" to connect to your server. You will then be prompted to login as a user. Type in ubuntu and press enter. You will now be asked to put in your passphrase for your private key.


![Ubuntu user and key passphrase](https://github.com/pross7973/2013-Coding-Competition-Problem/blob/master/Capture9.PNG?raw=true)


Now you are connected to your newly made AWS server!

##Important!!
Always make sure to stop your server on the AWS website when you are finished working with it, for it will accumulate expenses if left on for long periods of time.