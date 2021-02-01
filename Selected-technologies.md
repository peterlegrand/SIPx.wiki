Most of the selected technologies is based on Microsoft stack.  
![tech](https://user-images.githubusercontent.com/29529851/106486675-78fb7a80-64e4-11eb-93c6-040a679b4d24.png)  
## Microsoft SQL server
As the database, the Microsoft SQL server 2019 db is used. A single database is used for one platform. If multiple communities will use their copy of the platform, we might consider integrating multiple databases a later stage.
## Microsoft ASP.NET Core 3.1 API
### Swagger
Within this project / API server, swagger is used for API documentation and testing
### Dapper
In general, dapper is used for the database connection (dapper is developed by StackOverflow). It is a lighter database connection than Microsoft Entity Framework. It generates less overhead and works better with stored procedure.
### Enitity Framework
Still Entity Framework is used. But only for the authentication functionality. It does generate the standard authentication tables in the database which partly have been extended.
### The concept of code first or database first is not used. This because models are hardly used in the MVC concept. Instead Viewmodels are used which is based on a combination of tables. As almost all calls to the database are made on multiple tables (especially because of multi language support), regular models were not implemented. Instead, once a change is made on the database, the database is re-scripted and the script is copied in the script files.
## ASP.NET Core 3.1 MVC
the front end is based on this technology and is connecting to the API with a library to simplify the connection. It uses the "Shared" project to share the viewmodels.
### Syncfusion
Within the ASP.NET Core MVC, some components are coming from Syncfusion. Syncfusion has components for ASP.NET Core but also other frameworks such as React.
One component at the moment is not used from Syncfusion but from TinyMCE which is the rich text editor. The reason is that Syncfusion does not support multi images in the editor (or I didn't know how to do it). With TinyMCE, it can handle multiple images which will be renamed to get a unique name.
## Other front end solutions. 
One of the other solutions would be a mobile app.
## X-Unit
We did look into unit testing by X-Unit. But didn't implement yet.
## Azure
As a non-profit, Microsoft provide credits of about 400 USD per month for Azure usage.
## Messaging
At some stage, a messaging / call platform needs to be in integrated with SIP.

# the above choices are made because:
1. Well accepted technologies
2. Large support
3. Clear roadmap
4. Support for non-profits (Microsoft supports Non-profits as one of the best IT companies)
5. Current expertise.

We are open for other choices.