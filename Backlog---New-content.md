# Questions for design  
1. How should the content types be displayed as first step?  
2. Should for display purpose of content, should the status be used as color and the type as icon or the other way around.  
3. How should the create new content be organized?  
  - Should some of it contain 2 columns (shown with Language)  
  - Any suggestions on the look and feel?
  - Any other suggestion?   
  
# Remarks  
- Be ware that most of the examples of screens and information shown will depend on the configuration of the admin.  
- The actual look and feel depends on the way it will be created by the front end people with React tech  
# Introduction  
Creating new content consists of 2 steps:  
1. The user selects the type of content that he/she wants to create. 
2. Next, the user creates the actual content. 

# Content type selection  
The first step in creating content is the content type selection. The available content types depend on the configuration done by the admin.  
  
Part of this configuration is to determine which users can create which type of content. The result of this is that users will only see content types for which they have the right to create content. Thus, this will limit the number of content types. Based on business experience, this will not be more than 50 different content types.  
  
The content types are grouped by content type group. Also configured by the admin.  

Below are 3 examples of possible layout for this.  
![ContentType01](https://user-images.githubusercontent.com/29529851/108617266-733fe780-7447-11eb-8a46-e1133bccd7ee.png)  
  
![ContentType02](https://user-images.githubusercontent.com/29529851/108617270-7fc44000-7447-11eb-97d1-ec1859cdc795.png)  
  
![ContentType03](https://user-images.githubusercontent.com/29529851/108617275-894da800-7447-11eb-9e5d-dce9783383bf.png)  

Next, content will always have 2 attributes. They are in a certain status (e.g. draft, approved, obsolete) and they are of a certain type.  to make this visiual more clear we can assign an icon and a color to these.  I would suggest to assign the color to the status and the icon to the type. This because there will be less statuses than types. Also, I can imagine it is easier to assign a color to a status like yellow for draft, green for approved, and red for obsolete (there might be more statuses as this is as well configured by the admin).  

As a result, we can put icons in front of each of the types in the sample screens.  

Further, at this moment, for the content type groups we can specify a sequence for them to be shown. Within the content type groups, the content types are in alphabetical order.  
  
# Create new content  

the second step is to create the actual content based on the selected type. Below is an example of this:  
![ContentType04](https://user-images.githubusercontent.com/29529851/108619263-1b5cad00-7456-11eb-8bd0-211e2bb10bc1.png)  
  
Some general thoughts on the layout of this:  
- It shows the type with icon  
- It shows what the parent content is or it will show "No parent content"  
- Based on the content type you can manually create a code for the content (or it will automatically generate it, or it will not have a code)  
- It will have a title
- It has the * at the end of the field to indicate it is required
- It shows additional warning if for example no information has been filled in  
- It has a Rich text editor that also allows to include images. Also should allow hyperlinks and maybe embedded Youtube videos  
- It will show a couple of fixed drop downs such as Security level, Language and Status
- It will show the related organization (the main organization of the user)  
- It will show an optional link to a project  
- It will show classification values  
- It will show other attributes   