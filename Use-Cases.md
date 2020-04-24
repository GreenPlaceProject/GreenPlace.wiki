![Use Cases Diagram](https://user-images.githubusercontent.com/63249516/79688791-5e0f9080-8259-11ea-99df-8aa326936b85.jpeg)

Use Case Templates
---

**Name:**			Register   
**Brief Description:** 		Sign up to the system as a user         
**Actors:**                     User,  Fire-Base   
**Pre-Conditions:**		N/A  
**Basic Flow:**
  
1. The user writes user-name.     
2. The user writes a password, the length is between 4 to 8.     
3. The user rewrites the password again for confirmation.     
4. The user writes his e-mail address.     
5. The user clicks on "make a new user" button.     
6. The system confirms that the inputs are valid.    
7. A confirmation number is sent to the email.    
8. If the user did not receive the e-mail, a new confirmation code will be sent again.    
9. The user writes the confirmation number.    
10. The system confirms the number and signing up is finished.	  	 		


**Alternate Flow:**			N/A.  
**Exception Flow:**			N/A.  
**Post-Condition:**			A new user is added to the system and returns to the main screen. 
 
---

**Name:**			Login   
**Brief Description:** 		This use case describes how a registered user logs into the application        
**Actors:**     Users, Firebase DB   
**Pre-Conditions:**			Registration to the application  
**Basic Flow:**  
1. A login screen is displayed        
2. User enter his username & password and enter 'Login' button       
3. The system validates the username & password and logs the user into the system       
4. The system displays the main screen       
		
	
**Alternate Flow:**			N/A, the user can continue to use the application as guest.  
**Exception Flow:**			_Invalid Name / Password:_ If in the basic flow the system cannot validate the username & password - is invalid, and error message is displayed. The actor can type in a new name or password or choose to cancel the operation, at which point the use case ends.  
**Post-Condition:**			The system displays the main screen and the user is able to operate the "Add a location in the map", "Update a location in the map" and "Delete a location in the map" use cases.
 
---

**Name:**			Search by category.   
**Brief Description:** 		The user can filter places on the map by choosing specific category (for example: composter, fruit tree….).        
**Actors:**     User, Firebase DB.  
**Pre-Conditions:**			N/A.  
**Basic Flow:**  
1. The application display the map.        
2. The user filter places on the map by choosing category.        
3. The user enter 'filter' button.      
4. The map display only the places in this category.       
		
	
**Alternate Flow:**			N/A.  
**Exception Flow:**			N/A.  
**Post-Condition:**			The map display only the places in this category.

---

**Name:**                               Add a location in the map.

**Brief Description:**                  A registered user can add locations on the map.

**Actors:**                             User, Firebase DB.

**Pre-Conditions:**                     Registration and login to the application.

**Basic Flow:**
1.The user press on a location in the map.
2.The user press the 'pin' button.
3.The system lets the user choose the category the location is belong to.
4.A confirm message display to the user.
5.The user press the 'ok' button.
6.The system adds the location and the location's details from the DB.
7.The system lets the user to choose to add additional information about the location.
8.The system display confirm message: "the location has been added to the map successfully".

**Alternate Flow:**                     N/A.

**Exception Flow:**                     In any case of an error the system displays the message: "Error: cannot add the location, please try again".

**Post-Condition:**                     The location will appear on the map.

---

**Name:**			Update a location in the map.
**Brief Description:** 		A register user can update location by add or change details about this location, change it category…        
**Actors:**     User, Firebase DB.   
**Pre-Conditions:**			The user need to register and login to the application.  
**Basic Flow:**  
1. The user choose location on the map.        
2. The user press the 'edit' button.      
3. The user update the details.      
4. The user press the 'update' button.
5. A confirm message display to the user.
6. The system update the map.       
		
	
**Alternate Flow:**			N/A.  
**Exception Flow:**			N/A.       
**Post-Condition:**			The system display the updated map..



---

**Name:**			Delete a location in the map.   
**Brief Description:** 		A registered user can delete a locations from the map.        
**Actors:**     User, Firebase DB.   
**Pre-Conditions:**			Registration and login to the application.  
**Basic Flow:**  
1. The user press a location in the map.        
2. The user press the 'delete' button.       
3. A confirm message display to the user.       
4. The user press the 'ok' button.
5. The system deletes the location and the location's details from the DB.
6. The system display confirm message: "the location deleted from the map successfully ".       
		
	
**Alternate Flow:**			N/A.  
**Exception Flow:**			In any case of an error the system displays the message: "Error: cannot delete the location, please try again".       
**Post-Condition:**			The location will disappear from the map.







