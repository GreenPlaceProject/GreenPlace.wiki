Use Case Diagram
---

![Use Cases Diagram](https://user-images.githubusercontent.com/63249516/85221822-b0873d80-b3bf-11ea-8b3a-89b8e61554f0.jpeg)

Use Case Templates
---

**Name:**			Register   
**Brief Description:** 		Sign up to the system as a user.         
**Actors:**                     User,  Firebase DB.   
**Pre-Conditions:**		N/A  
**Basic Flow:**
  
1. The user writes user-name.     
2. The user writes a password.     
3. The user rewrites the password again for confirmation.          
4. The user clicks on 'confirm' button.         
	  	 		

**Alternate Flow:**			N/A  
**Exception Flow:**			_Invalid Fields_: an error message will be sent.  
**Post-Condition:**			A new user is added to the system and returns to the main screen. 
 
---

**Name:**			Login    
**Brief Description:** 		This use case describes how a registered user logs into the application.        
**Actors:**     User, Firebase DB   
**Pre-Conditions:**			Registration to the application.  
**Basic Flow:**  
1. A login screen is displayed.        
2. The user enter his username & password and enter 'Login' button.       
3. The system validates the username & password and logs the user into the system.       
4. The system displays the main screen.       
		
	
**Alternate Flow:**			N/A  
**Exception Flow:**			_Invalid Name / Password_: If in the basic flow the system cannot validate the username & password - is invalid, an error message is displayed.  
**Post-Condition:**			The user is logged in and the system displays the main screen.
 
---

**Name:**			Search by category.   
**Brief Description:** 		The user can filter places on the map by choosing specific category (for example: composter, fruit tree….).        
**Actors:**     User, Firebase DB.  
**Pre-Conditions:**			N/A.  
**Basic Flow:**  
1. A search tab is opened.        
2. The user filters places on the map by choosing category.        
3. The user enters 'filter' button.          
		
	
**Alternate Flow:**			N/A.  
**Exception Flow:**			N/A.  
**Post-Condition:**			The map display only the places in this category.

---

**Name:**			Add a location on the map.   
**Brief Description:** 		Registered users add a location on the map.       
**Actors:**     User, Firebase DB.   
**Pre-Conditions:**			Login to the application.  
**Basic Flow:**  
1. The user press on a location on the map.        
2. The user press the 'pin' button.       
3. The system lets the user choose the category the location is belong to.       
4. A confirm message display to the user.
5. The user press the 'ok' button.
6. The system lets the user to choose to add additional information about the location.
7. The system adds the location and the location's details to the DB.
8. The system display confirm message.       
		
	
**Alternate Flow:**			N/A.  
**Exception Flow:**			In any case of an error the system displays the message.      
**Post-Condition:**			The location will appear on the map.

---

**Name:**			Update a location on the map.  
**Brief Description:** 		Registered users update a location on the map.       
**Actors:**     User, Firebase DB.   
**Pre-Conditions:**			Login to the application.     
**Basic Flow:**  
1. The user choose a pinned location on the map.       
2. The user press the 'edit' button.      
3. The user update the details.      
4. The user press the 'update' button.
5. A confirm message display to the user.
6. The user press the 'ok' button to confirm the update.
5. The system update the location's details in the DB.
6. The system displays a confirm message.     
		
	
**Alternate Flow:**			N/A.  
**Exception Flow:**			In any case of an error the system displays the message.       
**Post-Condition:**			The system display the updated map..



---

**Name:**			Delete a location on the map.   
**Brief Description:** 		Registered users delete a location from the map.        
**Actors:**     User, Firebase DB.   
**Pre-Conditions:**			Login to the application.  
**Basic Flow:**  
1. The user choose a pinned location on the map.        
2. The user press the 'delete' button.       
3. A confirm message is displayed to the user.       
4. The user press the 'ok' button to confirm the deletion.
5. The system deletes the location and the location's details from the DB.
6. The system displays a confirm message.       
		
	
**Alternate Flow:**			N/A  
**Exception Flow:**			In any case of an error the system displays an error message.       
**Post-Condition:**			The location will disappear from the map.  

---

**Name:**			Add Category                       
**Brief Description:** 		This use case describes how an admin can add new a category to the app.        
**Actors:**     Admin/Master Admin, Firebase DB   
**Pre-Conditions:**			Login as admin/master admin to the application.  
**Basic Flow:**  
1. An edit screen for admin is displayed and the category list is shown.        
2. The admin enters the name of the new category and enters the 'Add' button.       
3. The system adds the new category to the database and renders the screen in order to show the updated category list.       
      
	
**Alternate Flow:**			N/A  
**Exception Flow:**			_Name of the category is missing_: If the admin hasn't entered the category name - an error message is displayed.  
**Post-Condition:**			The edit screen for admin is displayed.

---

**Name:**			Delete Category                         
**Brief Description:** 		This use case describes how an admin can delete an existing category from the app.        
**Actors:**     Admin/Master Admin, Firebase DB   
**Pre-Conditions:**			Login as admin/master admin to the application.  
**Basic Flow:**  
1. An edit screen for admin is displayed and the category list is shown.        
2. The admin clicks the category he wants to delete. 
3. 'Are you sure' alert is displayed on the screen and the admin clicks 'delete'.      
3. The system deletes the category from the database and renders the screen in order to show the updated category list.       
      
	
**Alternate Flow:**			N/A  
**Exception Flow:**			N/A  
**Post-Condition:**			The edit screen for admin is displayed.

---

**Name:**			Add Admin                   
**Brief Description:** 		This use case describes how a master admin can turn regular user to an admin.        
**Actors:**     Master Admin, Firebase DB   
**Pre-Conditions:**			Login as master admin to the application.  
**Basic Flow:**  
1. An edit screen for admin is displayed and the users' list is shown.
2. The master admin clicks the user he wants to turn to an admin. 
3. 'Are you sure' alert is displayed on the screen and the admin clicks 'make admin'.      
3. The system updates the database and renders the screen in order to show the updated users' list.       
      
	
**Alternate Flow:**			N/A  
**Exception Flow:**			N/A  
**Post-Condition:**			The edit screen for admin is displayed.  

---

**Name:**			Delete Admin                
**Brief Description:** 		This use case describes how a master admin can turn an admin user to a regular user.        
**Actors:**     Master Admin, Firebase DB   
**Pre-Conditions:**			Login as master admin to the application.  
**Basic Flow:**  
1. An edit screen for admin is displayed and the users' list is shown.
2. The master admin clicks the admin he wants to turn to a regular user. 
3. 'Are you sure' alert is displayed on the screen and the admin clicks 'regular user'.      
3. The system updates the database and renders the screen in order to show the updated users' list.       
      
	
**Alternate Flow:**			N/A  
**Exception Flow:**			N/A  
**Post-Condition:**			The edit screen for admin is displayed.  


**High Level Architecture**
---
![High Level Architecture](https://user-images.githubusercontent.com/63538974/81972770-c3258e80-962b-11ea-82a1-950e94e515a2.jpg)

**Use Case UML**
---
![Use Case UML](https://user-images.githubusercontent.com/63249516/85222613-496c8780-b3c5-11ea-87a8-c92048323acf.jpeg)

