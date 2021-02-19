The below is an example of the API of show content:  
`{  
  "contentId": 1,  
  "title": "What is Sustainable Energy?",  
  "description": "<html><head><meta http-equiv=\"content - type\" content=\"text / html; charset = UTF - 8\"><title></title></head><body><h1>What is Sustainable Energy?</h1><p>Sustainable energy is a form of energy that meets our today’s demand of energy without putting them in danger of getting expired or depleted and can be used over and over again. Sustainable energy should be widely encouraged as it does not cause any harm to the environment and is available widely free of cost. All renewable energy sources like solar, wind, geothermal, hydropower and ocean energy are sustainable as they are stable and available in plenty.<br><br> Sun will continue to provide sunlight till we all are here on earth, heat caused by the sun will continue to produce winds, the earth will continue to produce heat from inside and will not cool down anytime soon, movement of earth, sun and moon will not stop, and this will keep on producing tides. <br> </p> <p>The process of evaporation will cause water to evaporate that will fall down in the form of rain or ice which will go through rivers or streams and merge in the oceans and can be used to produce energy through hydropower. This clearly states that all these renewable energy sources are sustainable and will continue to provide energy to the coming generations.<br> </p> <p>There are many forms of sustainable energy sources that can be incorporated by countries to stop the use of fossil fuels. Sustainable energy does not include any sources that are derived from fossil fuels or waste products. This energy is replenishable and helps us to reduce greenhouse gas emissions and causes no damage to the environment. If we are going to use fossil fuels at a steady rate, they will expire soon and cause adverse effects on our planet.<br> <br> Fossil fuels are not considered as sustainable energy sources because they are limited, cause immense pollution by releasing harmful gases and are not available everywhere on earth. Fossil fuels normally include coal, oil and natural gas. Steps must be taken to reduce our dependency on fossil fuels as pose dangerous to the environment. Most of the counties have already started taking steps to make use of alternative energy sources.<br> </p> </body> </html>",
  "parentContentId": null,
  "parentContentTitle": "",
  "contentStatusName": "Active",
  "languageName": "English",
  "securityLevelName": "Level 1",
  "organizationName": "Absegami High School",
  "projectName": "No project",
  "projectId": 0,
  "organizationId": 1,
  "canEdit": true,
  "isOwner": true,
  "canClaimOwnership": true,
  "canComment": true,
  "canRate": true,
  "contentTypeId": 1,
  "contentTypeName": "Energy assignment",
  "creatorName": "John Cleese",
  "creatorId": 1,
  "createdDate": "2021-02-19T14:18:40.8979351+07:00",
  "modifierName": "John Cleese",
  "modifierId": 1,
  "modifiedDate": "2021-02-19T14:18:40.8983415+07:00",
  "classificationValues": [
    {
      "classificationValueId": 1,
      "classificationValueName": "Renewable energy",
      "classificationName": "Energy"
    },
    {
      "classificationValueId": 2,
      "classificationValueName": "North America",
      "classificationName": "Location"
    }
  ]
}`

As a very ugly current development you see below in MVC an example  
![ShowContent](https://user-images.githubusercontent.com/29529851/108470678-ea954000-72bc-11eb-9a79-e3483b57d1d5.png)  
  
# Some additional explanation on the API  
ContentId: the internal unique ID  
ParentContent: It can be that a content is for example a manual translation of an original content.  
ContentCode: This is the external exposed code. It can be NULL or show some code.  
CanEdit: If the user is allowed to edit this content, then this is true and we should have some button / icon or something that would open up in edit mode.  
IsOwner: If the user is the owner, then he/she can change the rights to the content. Again some kind of button / icon that opens up the dialog or something to change rights  
CanClaimOwnership: There are certain people that might be allowed to claim ownership to a content. Again a button / icon  
CanComment: will have in the future also function to add comment to this content. A user has or does not have rights for this.  
CanRate: will have in the future also function to add rating to this content. A user has or does not have rights for this.  
ModifierName and CreatorName probably should have a hyperlink to the dashboard of that user using the ModifierId and CreatorId  
Classifications and classification values: Depending on the content type, content can be linked to multiple classifications and within each classification to 0, 1, or more classification values.  
  

Just as an example (but please do your own idea) below you can see how icons / buttons are done in my MVC:  
![icons](https://user-images.githubusercontent.com/29529851/108471763-73f94200-72be-11eb-9049-81a7d85e1c94.png)  