### **Name: Gayathree Natarajan Iyer**
### **UMKC ID: 16227784**
### **Class ID: 20**
### Lab Assignment 10::
***


## **Question 1:** Create REST services for CRUD operation in MongoDB. Use this REST services and create Web Application which should have following features: 1) User can sign up or login 2) After signup/login, in next page display all the users and details of user 3) Provide options for update or delete user data. 
***
## **Answer:**  

## --> Registration Page where user can enter his/her first name, second name, email-ID, Password.

[Registration Page](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/Registration.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/Registration.PNG)

*****

## --> Filled Registration page where user has given his/her details.

[Filled Details](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/FilledRegistration.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/FilledRegistration.PNG)

*****

## --> The details entered by user is reflected in MongoDB.

[Entry in MongoDB](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/newDataMongo.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/newDataMongo.PNG)

*****

## --> Similarly, if user enters different details many times, MongoDB will appear like this:

[MongoDB with details](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/AllDataMongo.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/AllDataMongo.PNG)

*****

## --> Now, if user clicks on Login, User will be navigated to the CRUD Page.

[CRUD Page](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/CRUDpage.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/CRUDpage.PNG)

*****

## --> User can see all the details present in the MongoDB if he clicks on 'View Your Details' button.

[View Your Details](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/ViewDetails.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/ViewDetails.PNG)

*****

## --> If user wants to delete a single entry from MongoDB, User can choose the ID corresponding to that entry in MongoDB.

[Delete Entry](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/delete1.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/delete1.PNG)

*****

## --> Successfully Deleted message.

[Successfully Deleted message](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/delete2.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/delete2.PNG)

*****

## --> Now, user will be able to see that entry deleted from MongoDB. Now there are only 2 entries. The 3rd entry has been deleted by the user.

[Deleted from MongoDB](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/deletedMongo.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/deletedMongo.PNG)

*****

## --> The next time, user clicks on 'View Your Details', user will see only the 2 entries and not the deleted entry. 

[View Your Details after deletion](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/deletedCRUD.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/deletedCRUD.PNG)

*****

## --> Update can be done by mentioning the corresponding ID. Here, I have changed the email ID and Last name. 

[Update Details](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/Update.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/Update.PNG)

*****

## --> Successfully registered after update operation.

[Update successfull](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/update1.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/update1.PNG)

*****

## --> Update reflected in MongoDB.

[Update reflected in MongoDB](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/UpdatedMongo.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/UpdatedMongo.PNG)

*****

## --> Update reflected in CRUD page after user clicks on 'View your Details'.

[Update reflected in CRUD page](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/UpdateCRUD.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/UpdateCRUD.PNG)

*****
## **Question 2:** Deploy your application on to Amazon instance and share the URL. 
***
## **Answer:**  

## --> Create Environment in AWS.

[Create Environment](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/CreateEnvironment.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/CreateEnvironment.PNG)

*****

## --> AWS Result.

[AWS Output](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/AWS.PNG)

![](https://github.com/GayathreeIyer/Advanced-Software-Engineering/blob/master/Lab10/Documentation/AWS.PNG)

****

## --> AWS Link: https://us-west-2.console.aws.amazon.com/elasticbeanstalk/home?region=us-west-2#/environment/dashboard?applicationName=ASE_Lab10&environmentId=e-prkixtjd82

## --> Environment ID: e-prkixtjd82, URL: aselab10.aqg2ns4z7j.us-west-2.elasticbeanstalk.com 

**********
**********