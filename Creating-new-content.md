The following document shows the 2 steps on how to create new content in MVC. As I expect, this should work differently with React (As a SPA). The question thus is, how should the API be organized to support the react front end. 

This same 2 step approach will also be applicable for Organization type - New Organization, Project type - new project, person type - New person.
  
Step 1: The user selects the type of content  
Setp 2: The user will see the screen to enter new content based on the selection of the type  
 
![newcontent1](https://user-images.githubusercontent.com/29529851/108467157-5674aa00-72b7-11eb-8a6b-3ad8a16fd23c.png)  
  
![newcontent2](https://user-images.githubusercontent.com/29529851/108467192-642a2f80-72b7-11eb-9cc3-4a5d8f85cc97.png)  
  
Additional remarks:  
- Not all users can create content for all content types. For example there might be a content type such as "supporting documents from teachers" which can only be created by users with the role of teachers.  
- Depending on the selection of the content type, the screen of "New content" will show different data to be filled in. For example:  
  - Different classifications can be selected per content based on the content type  
  - Documents might have an user facing code (not the same as the internal ID). The creation of user facing codes depends on the type.  
  - Different types of content need different approval processes.  

Now, for the first screen the API does not need any input and returns something like: 
`[
  {
    "contentTypeGroupId": 1,
    "contentTypeGroupName": "Knowledge",
    "contentTypes": [
      {
        "contentTypeID": 1,
        "contentTypeGroupID": 1,
        "contentTypeName": "Climate knowledge"
      },
      {
        "contentTypeID": 2,
        "contentTypeGroupID": 1,
        "contentTypeName": "Soil knowledge"
      }
    ]
  },
  {
    "contentTypeGroupId": 2,
    "contentTypeGroupName": "Assignments",
    "contentTypes": [
      {
        "contentTypeID": 3,
        "contentTypeGroupID": 2,
        "contentTypeName": "General assignment"
      }
    ]
  }
]`

For the second screen, the API needs the ContentTypeId and will return for example (Will change a little as security is being adjusted.):
`{
  "contentTypeId": 1,
  "newId": 0,
  "contentStatusId": 0,
  "languageId": 0,
  "contentTypeName": "Climate knowledge",
  "title": null,
  "description": null,
  "securityLevelId": 1,
  "organizationId": 1,
  "projectId": 0,
  "creatorId": 0,
  "createdDate": "0001-01-01T00:00:00",
  "userId": null,
  "codePrefix": "a",
  "codeSuffix": "A",
  "codeTypeId": 2,
  "isRelationBasedEdit": false,
  "isRelationBasedEditSelectable": false,
  "isRelationBasedRead": false,
  "isRelationBasedReadSelectable": false,
  "isFreeEdit": false,
  "isFreeEditSelectable": false,
  "isFreeRead": false,
  "isFreeReadSelectable": false,
  "isOrganizationBasedEdit": false,
  "isOrganizationBasedEditParent": false,
  "isOrganizationBasedEditSub": false,
  "isOrganizationBasedEditSelectable": false,
  "isOrganizationBasedRead": false,
  "isOrganizationBasedReadParent": false,
  "isOrganizationBasedReadSub": false,
  "isOrganizationBasedReadSelectable": false,
  "isProjectBasedEdit": false,
  "isProjectBasedEditParent": false,
  "isProjectBasedEditSub": false,
  "isProjectBasedEditSelectable": false,
  "isProjectBasedRead": false,
  "isProjectBasedReadParent": false,
  "isProjectBasedReadSub": false,
  "isProjectBasedReadSelectable": false,
  "classifications": [
    {
      "classificationId": 1,
      "classificationValueId": 0,
      "classificationName": "Climate",
      "controlOverlayClick": "ControlOverlayClick1",
      "controlTarget": "#ControlButton1",
      "controlButton": "ControlButton1",
      "controlDialog": "ControlDialog1",
      "controlA": "ControlA1",
      "controlB": "ControlB1",
      "classificationLevels": [
        {
          "sequence": 1,
          "alphabetically": false,
          "canLink": true,
          "controlDropDownListId": null,
          "controlChange": null,
          "selectedClassificationValueId": 0,
          "classificationValues": [
            {
              "classificationValueId": 1,
              "name": "Group A",
              "parentValueID": 0
            },
            {
              "classificationValueId": 2,
              "name": "Group B",
              "parentValueID": 0
            },
            {
              "classificationValueId": 3,
              "name": "Group C",
              "parentValueID": 0
            },
            {
              "classificationValueId": 4,
              "name": "Group D",
              "parentValueID": 0
            },
            {
              "classificationValueId": 5,
              "name": "Group E",
              "parentValueID": 0
            }
          ]
        },
        {
          "sequence": 2,
          "alphabetically": false,
          "canLink": true,
          "controlDropDownListId": null,
          "controlChange": null,
          "selectedClassificationValueId": 0,
          "classificationValues": [
            {
              "classificationValueId": 21,
              "name": "Af",
              "parentValueID": 0
            },
            {
              "classificationValueId": 22,
              "name": "Am",
              "parentValueID": 0
            },
            {
              "classificationValueId": 24,
              "name": "As",
              "parentValueID": 0
            },
            {
              "classificationValueId": 23,
              "name": "Aw",
              "parentValueID": 0
            },
            {
              "classificationValueId": 27,
              "name": "BSh",
              "parentValueID": 0
            },
            {
              "classificationValueId": 28,
              "name": "BSk",
              "parentValueID": 0
            },
            {
              "classificationValueId": 25,
              "name": "BWh",
              "parentValueID": 0
            },
            {
              "classificationValueId": 26,
              "name": "BWk",
              "parentValueID": 0
            },
            {
              "classificationValueId": 29,
              "name": "Cfa",
              "parentValueID": 0
            },
            {
              "classificationValueId": 30,
              "name": "Cfb",
              "parentValueID": 0
            },
            {
              "classificationValueId": 31,
              "name": "Cfc",
              "parentValueID": 0
            },
            {
              "classificationValueId": 35,
              "name": "Csa",
              "parentValueID": 0
            },
            {
              "classificationValueId": 36,
              "name": "Csb",
              "parentValueID": 0
            },
            {
              "classificationValueId": 37,
              "name": "Csc",
              "parentValueID": 0
            },
            {
              "classificationValueId": 32,
              "name": "Cwa",
              "parentValueID": 0
            },
            {
              "classificationValueId": 33,
              "name": "Cwb",
              "parentValueID": 0
            },
            {
              "classificationValueId": 34,
              "name": "Cwc",
              "parentValueID": 0
            },
            {
              "classificationValueId": 38,
              "name": "Dfa",
              "parentValueID": 0
            },
            {
              "classificationValueId": 39,
              "name": "Dfb",
              "parentValueID": 0
            },
            {
              "classificationValueId": 40,
              "name": "Dfc",
              "parentValueID": 0
            },
            {
              "classificationValueId": 41,
              "name": "Dfd",
              "parentValueID": 0
            },
            {
              "classificationValueId": 42,
              "name": "Dsa",
              "parentValueID": 0
            },
            {
              "classificationValueId": 43,
              "name": "Dsb",
              "parentValueID": 0
            },
            {
              "classificationValueId": 44,
              "name": "Dsc",
              "parentValueID": 0
            },
            {
              "classificationValueId": 45,
              "name": "Dsd",
              "parentValueID": 0
            },
            {
              "classificationValueId": 46,
              "name": "Dwa",
              "parentValueID": 0
            },
            {
              "classificationValueId": 47,
              "name": "Dwb",
              "parentValueID": 0
            },
            {
              "classificationValueId": 48,
              "name": "Dwc",
              "parentValueID": 0
            },
            {
              "classificationValueId": 49,
              "name": "Dwd",
              "parentValueID": 0
            },
            {
              "classificationValueId": 50,
              "name": "EF",
              "parentValueID": 0
            },
            {
              "classificationValueId": 51,
              "name": "ET",
              "parentValueID": 0
            }
          ]
        }
      ],
      "classificationValues": null
    },
    {
      "classificationId": 2,
      "classificationValueId": 0,
      "classificationName": "Soil",
      "controlOverlayClick": "ControlOverlayClick2",
      "controlTarget": "#ControlButton2",
      "controlButton": "ControlButton2",
      "controlDialog": "ControlDialog2",
      "controlA": "ControlA2",
      "controlB": "ControlB2",
      "classificationLevels": [
        {
          "sequence": 1,
          "alphabetically": false,
          "canLink": true,
          "controlDropDownListId": null,
          "controlChange": null,
          "selectedClassificationValueId": 0,
          "classificationValues": [
            {
              "classificationValueId": 6,
              "name": "Alfisols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 7,
              "name": "Andisols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 8,
              "name": "Aridisols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 20,
              "name": "Beans",
              "parentValueID": 0
            },
            {
              "classificationValueId": 9,
              "name": "Entisols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 10,
              "name": "Gelisols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 11,
              "name": "Histosols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 12,
              "name": "Inceptisols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 13,
              "name": "Mollisols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 19,
              "name": "Oranges",
              "parentValueID": 0
            },
            {
              "classificationValueId": 14,
              "name": "Oxisols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 18,
              "name": "Potatos",
              "parentValueID": 0
            },
            {
              "classificationValueId": 15,
              "name": "Spodosols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 16,
              "name": "Ultisols",
              "parentValueID": 0
            },
            {
              "classificationValueId": 17,
              "name": "Vertisols",
              "parentValueID": 0
            }
          ]
        }
      ],
      "classificationValues": null
    },
    {
      "classificationId": 3,
      "classificationValueId": 0,
      "classificationName": "Crop",
      "controlOverlayClick": "ControlOverlayClick3",
      "controlTarget": "#ControlButton3",
      "controlButton": "ControlButton3",
      "controlDialog": "ControlDialog3",
      "controlA": "ControlA3",
      "controlB": "ControlB3",
      "classificationLevels": [
        {
          "sequence": 1,
          "alphabetically": false,
          "canLink": true,
          "controlDropDownListId": null,
          "controlChange": null,
          "selectedClassificationValueId": 0,
          "classificationValues": []
        }
      ],
      "classificationValues": null
    }
  ],
  "organizations": [
    {
      "organizationId": 1,
      "name": "US Department of Education"
    },
    {
      "organizationId": 2,
      "name": "New Jersey Department of Education"
    }
  ],
  "projects": [
    {
      "projectId": 2,
      "name": "Clean the beach 2020"
    },
    {
      "projectId": 1,
      "name": "Zero Waste"
    }
  ],
  "securityLevels": [
    {
      "securityLevelId": 1,
      "name": "Level 1"
    },
    {
      "securityLevelId": 10,
      "name": "Level 10"
    },
    {
      "securityLevelId": 2,
      "name": "Level 2"
    },
    {
      "securityLevelId": 3,
      "name": "Level 3"
    },
    {
      "securityLevelId": 4,
      "name": "Level 4"
    },
    {
      "securityLevelId": 5,
      "name": "Level 5"
    },
    {
      "securityLevelId": 6,
      "name": "Level 6"
    },
    {
      "securityLevelId": 7,
      "name": "Level 7"
    },
    {
      "securityLevelId": 8,
      "name": "Level 8"
    },
    {
      "securityLevelId": 9,
      "name": "Level 9"
    }
  ],
  "contentStatuses": [
    {
      "contentStatusId": 4,
      "name": "Approved"
    },
    {
      "contentStatusId": 1,
      "name": "Draft"
    },
    {
      "contentStatusId": 2,
      "name": "Pending"
    },
    {
      "contentStatusId": 3,
      "name": "Rejected"
    }
  ],
  "languages": [
    {
      "languageId": 39,
      "name": "Dutch, Flemish"
    },
    {
      "languageId": 41,
      "name": "English"
    }
  ]
}`