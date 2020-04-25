
***
<a href="https://ibb.co/5YfPThM"><img src="https://i.ibb.co/WDYLnvx/Use-Case-2.png" alt="Use-Case-2" border="0"></a>

### Use Case Template
## 1.Registration
* Brief Description:  the process to create an account in the system and get more options in the site.
* Actors:  users, service provider.
* Pre-Conditions:  None.
* Basic Flow:  
1.        The button of the registration was pressed
2.        The system will show two different options of accounts- one for users and one for service providers.
3.        After the choice of the type of the account the system will able three ways how to access the account- facebook, google or email and password. 
4.        After that the system will create a document with personal questions, the users will be able to skip and to answer this questions later.
5.        After that, the system will validate the information and save it in the database, and if all the information is valid the system will create an account.
6.        The user/service provider will get the page of the login. 
* Alternative Flow:
* 3.1.        In a case that one of the way of access failed the system will send an error message.
* 3.2.        If the chosen way to access is email and password, the system will send an email to confirm that.
* 4.1.        If the the questions answer are not valid the system will let the user/service provider to answer this question again.  
* Post Conditions:  The system will create a new account for the user, for the service provider the account will be created after the permision of the admins.
## 2.Login
* Brief Description: The user/service provider/admin enter to his account and get permissions 
* Actors: users, service provider, admin.
* Pre-Conditions: the user/service provider have an account.
* Basic Flow:
1.        The login button was pressed
2.        The user/admin/service provider choose one of the following ways to access-Facebook, Google, Email and password
3.        The system will check if the details are correct, if the account exists and  the details are correct the system will give permissions according to the account type.
* Alternative Flow:
* 2.1.        If the user/service provider/admin press the button "Forget Password" a temporary password will be send to his email.
* 3.1.        If the system not recognize the account/the details are wrong, the system will send an error message.
* Post Conditions: The user/service provider/admin will be able to access to his account and get permissions.
## 3.Edit Profile
* Brief Description: The service provider will custom and edit his profile.
* Actors: service provider.
* Pre-Conditions: the service provider log in the system sucssesfully.
* Basic Flow:
1.       The service provider request for the system to edit his profile page
2.       The system send the service provider custom page to edit his profile.
3.       The service provider custom his page(edit/change/add/delete).
4.       The service provider save the edit.
5.       The system save the changes in the database.
6.       The system upload the changes.
* Alternative Flow:
* 5.1.        If the system failed to save the changes, An message that describe the problem will be uploaded 
* Post Conditions: The system will save and show the changes that the service provider did.
## 4.Search
* Brief Description: The user can search a activity/service
* Actors: users.
* Pre-Conditions: None.
* Basic Flow:
1.        The system show three kind of search- by category, by location, by username and password.
2.        The user will chose the type of search and will use it.
3.        The system will create a query with the the paramters of the user.
4.        The system will upload the query result in the same page.
* Alternative Flow:
* 2.1.         If the user select a catgory, all the sub categories will show too(if theres any).
* 4.1.         If the system don't find results to the query, the system will inform the user.
* Post Conditions: The user will get information about all the services/activities related to his search.
## 5.Request for Service
* Brief Description: the user request for a connection with a specific service provider.
* Actors: users.
* Pre-Conditions: the user log in the system sucssesfully.
* Basic Flow: 
1.	 The user press the connection’s button with the chosen provider.
2.	 The system will charge a connection’s form that the user will fill adequately.
3.	 The system will save the request of the client in the database.
4.	 The system will send to the service provider the request of the client and will wait for response.
5.	 The system will  notify the user about the status of the request.
6.	 If the service provider is interested in continuing the connection, an option for chatting will be available.
7.	 The system will send a feedback to the user waiting for the answer’s user at this step.
* Alternative Flow:
*          3.1. in the case of wrong filling, the system will notify adequately.
*          6.1. in the case that the provider is not interested to continue the connection on the website, the system will send a message adequately.
* Post Conditions: a contact with the provider is manage.
## 6.Chat
* Brief Description: The user can request a connection with a specific service provider by a chat of the system.
* Actors: users, service provider.
* Pre-Conditions: The service provider and the user log in the system sucssesfully.
* Basic Flow:
1.	  The user press the connection’s button with the provider chosen by the chat.
2.	  The system will open a window for connection.
3.	  The system will handle a two-sided discuss/chat between the user and the provider.
4.	  The system will notify for received messages.
5.	  The system will save the documentation of the discussion (in email/database)
* Alternative Flow:         None.
* Post Conditions: the user received an answer for his request and get informations from the service provider.
## 7.Manage website
* Brief Description: The admin can edit all the items in the website.
* Actors: admin.
* Pre-Conditions: The admin log in the system sucssesfully.
* Basic Flow:
1.	 The system will display the website in a way that the admin could edit items (which allow editing ) and edit by pressing the adequate button.
2.	 The admin will choose the wanted option of the item to edit.
3.	 The admin will do an add/delete/edit item and will save the changes.
4.	 The system will save the new changes and will update them adequately in the database.
* Alternative Flow:
* 4.1.	      In the case of unsuccessful saved of the changes, the system will display an adequate message.
* Post Conditions: The system will display a status that the data was update successfully and will display the done changes . 
## 8.Get statistics
* Brief Description: Get information and reports from the database.
* Actors: admin.
* Pre-Conditions: The admin log in the system sucssesfully.
* Basic Flow:
1.	   The administrator will request for reports according to specific criteria of his choice.
2.	   The system will apply a query from the database according to the admin’s choice.
3.	   The system will make a report which display the wanted data.
4.	   The system will display to the admin the report in a new internet’s page .
* Alternative Flow:
* 2.1.       In the case of unsuccessful creation of a query due to the criteria, the system will return an adequate message.
* 3.1.       In the case of unavailable data, the system will return an adequate message.
* Post Conditions: The administrator received the wanted report of his request. 
