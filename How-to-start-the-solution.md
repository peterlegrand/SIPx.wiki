There are a few steps to follow to start the solution. The reason for this is that the database needs to be generated. Once the database is generated, you can simplify the start of the solution. Steps to follow arE:
1. Start Visual studio as Admin  
As the connection string for the database is set to local and integrated security, nothing has to be changed for this.  
2. Open the solution as downloaded from github
3. Open the following screen:  
![start01](https://user-images.githubusercontent.com/29529851/106483809-85ca9f00-64e1-11eb-96c6-0ae643092fa2.png)
4. From the following screen set the startup as shown:  
![start02](https://user-images.githubusercontent.com/29529851/106483950-ae529900-64e1-11eb-944d-febf9b020a5a.png)
5. Start the solution by the green start icon in the button bar.
6. Once it is started, the browser will open with 2 tabs. One for the MVC application and one for Swagger for the API definition.  
  Open https://localhost:44393/CreateDB/ (which is the local address of the API server. The following page will be shown.  
![Start03](https://user-images.githubusercontent.com/29529851/106484826-90d1ff00-64e2-11eb-97bd-0853baac64f5.png)  
7. Click the Create DB button. It looks like nothing is happening but once the throbber (the icon on the tab of the browser) is stopped, the database is created. Alternatively, you might get an error message. In that case, please let me know.