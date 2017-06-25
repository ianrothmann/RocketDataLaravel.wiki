The `ManipulationDefinition` class provides the definition for the `ManipulationHandler` class.

```php


```


The definition typically returns:
```json
{
    "fields": {
        "name": {
            "isOptional": true,
            "isReadOnly": false,
            "validators": [],
            "canAdd": true,
            "canEdit": true,
            "namePrefix": null,
            "fieldId": "name",
            "fieldName": "name",
            "dataType": "text",
            "label": "Name",
            "shortLabel": null
        },
        "profilepic": {
            "relationshipName": "profilepic",
            "isOptional": true,
            "isReadOnly": false,
            "validators": [],
            "canAdd": true,
            "canEdit": true,
            "namePrefix": null,
            "fieldId": "profilepic",
            "fieldName": "profilepic",
            "dataType": "image",
            "label": "Profile picture",
            "shortLabel": null
        },
        "files": {
            "pivot": null,
            "relationshipName": "files",
            "isOptional": true,
            "isReadOnly": false,
            "validators": [],
            "canAdd": true,
            "canEdit": true,
            "namePrefix": null,
            "fieldId": "files",
            "fieldName": "files",
            "dataType": "file",
            "label": "Files",
            "shortLabel": null
        },
        "company.companyname": {
            "isOptional": true,
            "isReadOnly": false,
            "validators": [],
            "canAdd": true,
            "canEdit": true,
            "namePrefix": "company",
            "fieldId": "company.companyname",
            "fieldName": "companyname",
            "dataType": "text",
            "label": "Name",
            "shortLabel": null
        }
    },
    "className": "App\\Models\\Fakeperson",
    "primaryKey": "fakepersonid"
}
```