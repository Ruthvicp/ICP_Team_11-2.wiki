## Objective : To create a collection in mlab, insert a document to database and perform searching using the mobile number

### Submitted by

**Member 1 : Ruthvic Punyamurtula**

**Class Id : 30**

**Member 2 : Navya Ramya Sirisha**

**Class Id : 26**


***

### Procedure : 

First signup for mlab @ https://mlab.com. Create a new database (in this case) of type AWS - sandbox free version

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/Db_Type.JPG)

Then register the database name and submit the order to create database.

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/db_created.JPG)

Now, create a new collection in the mlab management portal. In the management portal, find the collections tab and click on add collection. Add a name to it and click on create. 

Next we create a user for DB by clicking on Users tab -> add database user.

Create a DB username and password to access it from the URL.

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/db_user.JPG)

Now let us perform basic insertion into document and then searching for the content in it.

We can add a new doc from the portal and insert the content to it from the mlab online editor or we insert data into the created document.

After the document is created an id is generated automatically for each doc in mlab.

The code snippet for inserting the data into document is given below

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/code_Insert.JPG)

after we insert it, click on the document in the mlab to verify the data

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/doc.JPG)

By this we complete the insertion. Now proceed by searching the content from the document.

The code snippet is shown below

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/Code_mobile.JPG)


***


### Output screenshots

we take the coded js files into webstorm or even run them on console.

1. Server is connected

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/Server_connected.JPG)

2. Data Inserted into document

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/inserted_data.JPG)

console content

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/inserted_output.JPG)

3. Searching data from the document

The console output is

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP9/Documentation/output.JPG)

For images on mlab and Db creation, please check the images at https://github.com/Ruthvicp/ICP_Team_11-2/tree/master/ICP9/Documentation


***

### ICP partner Wiki page is given below

https://github.com/navyaramyasirisha/ICP_ASSIGNMENTS/wiki/ICP9

***

### References

* http://docs.mlab.com/