## Objective : To create a web service and deploy it in Heroku 

### Submitted by : 

**Member 1 : Ruthvic Punyamurtula**

**Class Id : 30**

**Member 2 : Navya Ramya Sirisha**

**Class Id : 26**

***

### Prerequisites and dependecies : 

1. Before we proceed by creating the node js application, we need to install the following

* npm
* node
* git

Open command prompt and check the versions by giving the commands as shown below

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/dependencies.JPG)

2. Now create a free account in Heroku and verify the user. You can create your account at www.heroku.com. Then confirm the user to proceed.

Then download the heroku CLI version from https://devcenter.heroku.com/articles/heroku-cli#download-and-install
After installation you can check the version as shown in the image below

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/heroku_version.JPG)

Now the initial setup is ready and we can proceed with the next step.


***


### Procedure : 

Create a node js application with any webservice. In this case I have used google charts shown in the code snippet below

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/code_snip.JPG)

For the pie charts, we retrieve the data from the document created in mongo DB

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/mongo_doc.JPG)

Go to the project repository in command prompt and add heroku dependency to it as shown in the below image

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/heroku_install.JPG)

Now login to your heroku account from the command prompt

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/heroku_login_cmd.JPG)

Once the app is created we can test in the local host as shown in the below image

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/heroku_running.JPG)

We can check the application at  http://localhost:5000

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/heroku_local.JPG)

After testing we need to push the code to the remote repository to deploy on to heroku cloud platform

* First initialize git and add the files to git staging

* Now commit the code and push to remote repository

* Then create the app in heroku using "heroku create"

The above steps are covered in the below image

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/heroku_create.JPG)

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/git_push.JPG)

Now our application is deployed on the heroku cloud platform and can be accessed in the given URL
shown when the "heroku create" is run.

We can also check the deployed application in heroku dashboard as shown below

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/heroku_dashboard.JPG)

My application deployed on heroku can be accessed at https://obscure-sierra-41123.herokuapp.com/

output

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP10/Documentation/heroku_output.JPG)


***


### ICP partner Sirisha Wiki page : 
https://github.com/navyaramyasirisha/ICP_ASSIGNMENTS/wiki/ICP-10


***


### References : 

* https://devcenter.heroku.com/articles/heroku-cli#getting-started
* https://devcenter.heroku.com/articles/heroku-cli#windows










