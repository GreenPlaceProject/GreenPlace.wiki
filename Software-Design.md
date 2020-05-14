![Use Cases Diagram](https://user-images.githubusercontent.com/63057300/80966125-8d5afb80-8e1c-11ea-8750-2c2f81ef7ef1.jpeg)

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
  
  
**High Level Architecture**
---
![High Level Architecture](https://user-images.githubusercontent.com/63538974/81972770-c3258e80-962b-11ea-82a1-950e94e515a2.jpg)

**Use Case UML**
---
![Use Case UML](https://user-images.githubusercontent.com/63538974/81971398-af792880-9629-11ea-814f-88341e1d9485.jpg)

