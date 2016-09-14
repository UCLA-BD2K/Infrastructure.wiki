# Setting up and deployment 
* Go to https://us-west-2.console.aws.amazon.com and login 
* Clone the git repo to your local machine 
* Select the contents inside the folder and make a zip file 
* Select the environment to be pre configured to NodeJS
* In the configuration section, pick the Apache server, instead of the Nginx server 
* Upload the zip file in the deploy section

##Troubleshooting 

- 502 Error: make sure the server type is Apache and the port is set to 8081 instead of the usual 3000 or 8000
- Make sure that your configuration settings are as follows
![Sorry I can't find the image](https://github.com/UCLA-BD2K/Infrastructure/blob/master/Screen%20Shot%202016-09-14%20at%2011.30.56%20AM.png)