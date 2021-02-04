# General  
Project types are the defination / template for projects. Projects can be applied to any functionality in the software that requires grouping of information. To have the analogy to software development. Project types are kind of classes, while projects are the objects.  
  
# tables an fields  
ProjectTypes contains the project type specific information.  
ProjectTypes.CreatorId Is a link to the user who created the project type.   
ProjectTypes.CreateDate Is the time / date that the project type was created.   
ProjectTypes.ModifierId Is a link to the user who Modified last the project type.   
ProjectTypes.ModifiedDate Is the time / date that the project type was modified.   
  
ProjectTypeLanguages contains the project language speficic information. it can have one record per active language.  
ProjectTypeLanguages.LanguageId a link to the active language.   
ProjectTypeLanguages.Name The name of the project type  
ProjectTypeLanguages.Description additional explanation on the project type in HTML format. This is besides help that is explained below  
ProjectTypeLanguages.MouseOver  Adiditional description of the project type when the user moves the mouse over the name.  
ProjectTypeLanguages.MenuName If somehow the project type is shown in a menu, then this is what is shown  

ChangeLogProjectType... Each of the project type tables has a ChangeLog table.  
ReadLogProjectType...CUD Each of the project type tables has a ReadLogProjectType...CUD table that indicates who has seen the exact reacord in read, update or delete screen.  
ReadLogProjectType...List Each of the project type tables has a ReadLogProjectType...List table that indicates who has see the projec type ... table content in a list (which means they saw all the records of that table but not all details).  

ProjectTypeLanguages.CreatorId Is a link to the user who created the project type.   
ProjectTypeLanguages.CreateDate Is the time / date that the project type was created.   
ProjectTypeLanguages.ModifierId Is a link to the user who Modified last the project type.   
ProjectTypeLanguages.ModifiedDate Is the time / date that the project type was modified.   

# Rights for create / edit ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#rights-for-create--edit)) 
Add checkbox for everyone this in combination with the security level.
In : 
ProjectTypes.IsallCanCreate: This will be copied to the project and indicated that everyone (based on security level) can create the project
ProjectTypes.IsAllCanModify: This will be copied to the project and indicated that everyone (based on security level) can update the project
ProjectTypes.IsModifySelectable: This indicated that the "owner of the project can modify who can modify the project

ProjectTypeCreateRole: People in these roles and the right security level can create this project.
ProjectTypeEditRole: This table will be copied to ProjectsEditRole and people in this role and the security level can edit the project.

# Rights for read ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#rights-for-read))  
ProjectTypes.IsAllCanRead: This will be copied to the project and indicated that everyone (based on security level) can read the project
ProjectTypes.IsReadSelectable: This indicated that the "owner of the project can modify who can modify the project

ProjectTypeReadRole: This table will be copied to ProjectsReadRole and people in this role and the security level can read the project.

# Rights for ownership ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#rights-for-ownership))  
ProjectTypeOwnershipRole: People in these roles and the right security level are owner of the project and can set read and update rights. This table will not be copied to projects. That means if the rights of read and update need to be modified, than who can update that is defined on the projecttype level.

# Possible relations ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#possible-relations))  
With the following 2 tables it is defined which types of tables can be child projects. It also gives more information on this for example why these project types.   
ProjectTypeChildProjectTypeLanguages  
ProjectTypeChildProjectTypes  
Further in the ProjectTypes.HasAnyChildProject field will bypass the above tables and allows any child relation. 

For the non hierarchical relation. The following two tables are used. Again information on the relation can be entered. Also the relation between projects has a type defined in ProjectMatrixTypes  
ProjectTypeMatrixes  
ProjectTypeMatrixLanguages  
Further in the ProjectTypes.HasAnyMatrixProject field will bypass the above tables and allows any relation. This has to be the case also from the receiving project and its type.  

# Codes for objects ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#codes-for-objects))  
ProjectTypes.CodePrefix: defines the code prefix used.  
ProjectTypes.CodeSuffix: defines the code suffix used.  
ProjectTypes.CodeTypeID: Defines what type of code will apply to projects of this type. The types are defined in table CodeTypes.  
ProjectTypes.IncludeParentCode: Will concatenate the parent project code if checked.
  
# Color and icon ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#color-and-icon))  
ProjectTypes.IconId  will be matched to Icons.IconId  
ProjectTypes.Color is RGB string  
  
# Security level ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#security-level))  
ProjectTypes.SecurityLevelId is copied to Projects.SecurityLevelId
ProjectTypes.CanModifySecurityLevelId if checked then project owners can change Projects.SecurityLevelId
  
# Approval process ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#approval-process))  
ProjectTypes.ApprovalProcessTemplateId will contain the process template that is used to approve new projects of this type.  
If blank than this project of this type does not need to be approved  
Users that matches in this process template are the users that can approve this project of this type.    
  
# Can rate ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#can-comment))  
ProjectTypes.RatingProcessTemplateId   will contain the process template that is used to rate new projects of this type.   
If blank then this project of this type cannot be rated   
Users that matches in this process template are the users that can rate this project of this type.    
      
# Can comment ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#can-comment))  
ProjectTypes.ContentTypeId Comments of this content type can be created. The users defined in this content type can create the comment.  

# Properties ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#properties))  
ProjectTypeProperties  This table will contain the properties that can be defined for the projects of this type. In the table ObjectTypePropertyStatuses it is defined it it is required, options, and if multiple property values can be selected.  

# Classifications ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#classifications))  
ProjectTypeClassificaitons  This table will contain the classifications that can be defined for the projects of this type. In the table ObjectTypeClassificationStatuses it is defined it it is required, options, and if multiple classificaiton values can be selected.  
  
# Contents  ([Req.](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements#help))  
ProjectTypeContents will contain the link to content for help. Multiple contents can be linked. For example for different languages. Also different types of help can be created which is defined in ProjectTypeContents.ExplanationTypeId in the table ExplanationTypes.  

### Links:  
[Requirements](https://github.com/peterlegrand/SIPx/wiki/Project-type-requirements)    
[Project type](https://github.com/peterlegrand/SIPx/wiki/Project-type)  
[Objects](https://github.com/peterlegrand/SIPx/wiki/Object-list)  
[Technical design](https://github.com/peterlegrand/SIPx/wiki/Technical-design)  
[Home](https://github.com/peterlegrand/SIPx/wiki)  