The front end consists of 2 areas:    
1. Area of logged in user (front)   
2. Non registered user access (home)  
  
The non-registered area is a scaled down version of the logged in user area. Basically the idea is that internally the non registered user is a anonymous user.  
  
These screens would have the following structure:  
# Home  
![Home](https://user-images.githubusercontent.com/29529851/106547044-066bb880-653f-11eb-9cb7-5b568ca0e168.png)  

1. Global search: will search anything in the system. For Home this is mainly content (knowledge)  
2. Advanced search will redirect to a page to advance search content.
3. Login: Shows the page to login for an existing user  
4. English: the dropdown to select the language to show all the interface  
5. General Menu: this is configured and provided by API. Could be showing the different types of content as one menu option as an example. But also general things like contact.
6. Dashboard: provided fully by API including title, number of panels, size and content of panels.
Example of this is shown below.  
![dashboardsample](https://user-images.githubusercontent.com/29529851/106547464-d7097b80-653f-11eb-94bb-b92c10977eb9.png)
# Front  
![Front](https://user-images.githubusercontent.com/29529851/106547964-c1488600-6540-11eb-8252-341084b96ba6.png)

In addition to the home, below are the extra and different functions explained:  
1. Global search: Will include all entities such as content, people, workflows, .... Also, the information shown depends on the security level of the user. With the dropdown next to it, you can select global or specific search such as search for only people. 
2. Advanced search: Based on the selection in the dropdown, a different redirect will be executed. For example advanced search for content, workflows, people, organizations, ...  
3. Preferences: will redirect to a screen where settings such as user language can be set. Also, the personal dashboard can be created, and the personal menu can be adjusted.  
3. Logout  
4. General menu  Will be different from the home general menu.  
5. User menu: this will have many options such as create (content, people, organizations, projects) calendars, todo lists, ... Most of these will redirect to other pages. Exception is the searchboxes which will not redirect but let you search directly the result instead will be shown in a new page.  
![UserMenuSample](https://user-images.githubusercontent.com/29529851/106548203-2c925800-6541-11eb-9ad7-2ccae49a3397.png)  
6. Dashboard: will show personalized dashboard only showing information based on the rights of the user.

 