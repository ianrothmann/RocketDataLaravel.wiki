The `ManipulationDefinition` class provides the definition for the `ManipulationHandler` class.

## Fields

### Attributes
Attributes are specified using the `EditableField` class. Constructor takes:
`$fieldName, $dataType, $label`

```php
        $field=new EditableField('email','text','Email address');        
        $field->addValidator('email')
              ->optional(false) //default false
              ->readOnly(false) //default false
              ->canAdd(true) //default true
              ->canEdit(true)  //default true
              ->setShortLabel('Email');
```

### Relationship Fields
Relationship fields have all the `EditableField` methods, but the relationship name is specified instead of the field name.

#### BelongsToField
Constructor takes `$relationshipName, $dataType, $label`. It is used on BelongsTo relationships. Typically to generate a drop down on client side.

It could have a value array/collection specified, specified with the id column name and the description column name in the value array / collection.

```php
$field=new BelongsToField('company','image','Profile picture'))
           ->setValues(Fakecompany::all(),'fakecompanyid','companyname');
```
this would result in:
```json
"company": {
            "relationshipName": "company",
            "idFieldName": "fakecompanyid",
            "descriptorFieldName": "companyname",
            "values": [
                {
                    "fakecompanyid": 1,
                    "companyname": "Hane and Sons",
                    "contractmonths": 20
                },
etc.
```

#### BelongsToManyField
Constructor takes similar to `BelongsToField`. It could also have a value collection.
It takes `addPivot` in addition, if you want to define pivot columns.
```php
(new BelongsToManyField('files','file','Files'))
     ->addPivot(new EditableField('fileorder','number','File order'))
```
## Sub-models
Sometimes is is necessary to have a form that edits multiple related models at once. It supports `belongsTo` and `hasOne` relations. For instance, if `company` hasOne `chairman`, it is possible to have a form with person and student fields. Or if `person` belongsTo `company`, it is also possible to edit a person and a company at once. This use case is rare but still supported. It works as follows:

```php
 $def->subModel('chairman')
            ->addField(new EditableField('name','text','Name'))
            ->addField((new EditableField('email','text','Email')))
            ->addRelationField((new BelongsToField('profilepic','image','Profile picture')))
            ->addRelationField((new BelongsToManyField('files','file','Files'))
                ->addPivot(new EditableField('fileorder','number','File order'))
            );
```


## Example

This definition
```php
$def=new ManipulationDefinition(Fakeperson::class);

        $def->addField(new EditableField('name','text','Name'))
            ->addField((new EditableField('email','text','Email')))
            ->addRelationField((new BelongsToField('profilepic','image','Profile picture')))
            ->addRelationField((new BelongsToManyField('files','file','Files'))
                                ->addPivot(new EditableField('fileorder','number','File order'))
            );


        $def->subModel('company')
                ->addField((new EditableField('companyname','text','Name')))
                ->addField((new EditableField('contractmonths','text','Name')));
        
        return $def;
```
returns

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
        "email": {
            "isOptional": true,
            "isReadOnly": false,
            "validators": [],
            "canAdd": true,
            "canEdit": true,
            "namePrefix": null,
            "fieldId": "email",
            "fieldName": "email",
            "dataType": "text",
            "label": "Email",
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
            "pivot": [
                {
                    "isOptional": true,
                    "isReadOnly": false,
                    "validators": [],
                    "canAdd": true,
                    "canEdit": true,
                    "namePrefix": null,
                    "fieldId": "fileorder",
                    "fieldName": "fileorder",
                    "dataType": "number",
                    "label": "File order",
                    "shortLabel": null
                }
            ],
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
        },
        "company.contractmonths": {
            "isOptional": true,
            "isReadOnly": false,
            "validators": [],
            "canAdd": true,
            "canEdit": true,
            "namePrefix": "company",
            "fieldId": "company.contractmonths",
            "fieldName": "contractmonths",
            "dataType": "text",
            "label": "Name",
            "shortLabel": null
        }
    },
    "className": "App\\Models\\Fakeperson",
    "primaryKey": "fakepersonid"
}
```