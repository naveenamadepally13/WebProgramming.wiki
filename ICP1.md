# ICP1

**Name**: Naveena Madepally **Class ID**: 8

### Assignment Objective:

The purpose of this ICP is to :
1. Develop a html page that displays documentation for the git repository creation for Web/Mobile Programming Course.
2. Add the notifications icon and profile image along with recently opened tabs in the google web page template provided.
3. Create a git repository.
4. Installing webStrom IDE.

### Languages Used:

HTML, CSS

### Tool Used: 

WebStorm, GitHub

### Introduction:

The HTML page will display the step by step documentation for the git repository creation for Web/Mobile Programming Course, including the screenshots and a youtube video linked in the page. Webstorm IDE installation.

### Design/Implementation:

**Create a git repository**
1. Create an account in github.com.
2. In repositories tab click new button.
3. Enter repository name and click on create repository.
4. Clone the repository in local.

**Webstorm installation**
1. Download webstorm IDE setup file from jetbrains.com.
2. Install the setup file as per the instructions provided.

**HTML page creation for documentation page**
1. Open the cloned repository in webstorm.
2. Create a directory with name ICP1 with sub directories Source and documentation.
3. Inside documentation directory create index.html page.
4. Inside source directory add screenshot images of the git repository creation.

**Google template page creation**
1. Clone the index.html page template provided into the ICP1 directory.

**UI Design:**
 
The HTML page is designed such the it consists of 
 
**Code:**

**Customer Service:**

We have implemented service for accessing Rest API.

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/service1.png)

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/service.png)

**DBConfig:**

Configured Express in the file and created server on port 4000. Added connection string of DB in the file.
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/dbconfig.png)

**Customer Model:**

In this file we have created model for mongoDB collection for customers
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/dbschema.png)

**Customer Route:**

In this file we have added routes for accessing customer data via REST API.
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer_route.png)

**Customer List and Delete**

This file contains the logic to display all the customers and delete any customer from DB.
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer_ts.png)

**Create Customer**

This file has logic to create new customer and store it in DB
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/create_ts.png)

**Update Customer**

This file contains logic to update the existing customer data and store the same in DB.
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/update_ts.png)

**Contribution**

**Naveena Madepally -17**

1. Setup the project repository.

2. Added DB configs and server configuration in project.

3. Implemented Update and delete functionality.

4.Added UI for customer details grid.

5. Documentation. 

**Neha Navgale - 19**

1. Setup the APP and basic installations.

2. Created mongoDB cluster and added schema and routing in project.

3. Implemented add and list functionality

4. Added UI for customer add form.

5. Documentation

**Conclusion:**
While working on this assignment we learned about creating REST API using Node and perform CRUD operation from angular application.