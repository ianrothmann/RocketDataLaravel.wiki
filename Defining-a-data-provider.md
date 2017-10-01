The data provider is a fluent interface that automatically implements the model default meta (thus saving code). The model meta could be overridden in the controller if custom functionality is needed. It could even go so far that a custom display definition could be provided.

## Defining the route
It should be defined in a `POST` route, for instance:

```php
Route::post('/examples/rocketlist/data', 'Examples\RocketController@basicRocketListDataProvider')->name('rocketlist.basic');
```

## Bootstrapping the data provider
Call the `rocketDefinition()` static function on the model.

```php
public function rocketCrudTableDataProvider(Request $request){
        return Fakeperson::rocketDefinition()
... [MORE HERE]
    }
```

## Defining the data query
The data query is used to feed the display with data (Table, list etc)

If all records should be displayed, use `listAllRecords`:
```php
public function rocketCrudTableDataProvider(Request $request){
        return Fakeperson::rocketDefinition()
                ->listAllRecords()
... [MORE HERE]
    }
```


If it should be queried, use `listQueriedBy(function($query){..query here...})`:
```php
public function rocketCrudTableDataProvider(Request $request){
        return Fakeperson::rocketDefinition()
              ->listQueriedBy(function($query){
                $query->where('column','<','2');
            })
... [MORE HERE]
    }
```

Any other complex queries would require a custom display definition. It would support most types of queries, group by etc. Please see `$displayDefinition` for more information.

```php
->withDisplayDefinition($displayDefinition)
```

## Defining the fields

If the purpose is to display the field, view the field, edit and add the field you may use
`->with('fieldname')` or `->with(['fieldname1','fieldname2'])`

### Fields for specific purposes
Only for display:
`->withListOnly`

Only for display and view
`->withListViewOnly`

Only for view:
`->withViewOnly`

Only for display and view
`->withListViewOnly`

Only for view, edit and add
`->withViewEditAddOnly`

Only for edit
`->withEditOnly`

Only for add
`->withAddOnly`


### Overriding meta
All of the beforementioned functions take a first parameter `$fieldIdOrArray` and a closure as a second parameter. The closure receives the field definition as a parameter. This depends on the field type (see Fieldset documentation).

You can override the metadata inside the field.

Here are some examples:
```php
->with('profilepic',function(RocketImageField $image){
                $image->processImageWith(function(Image $image){
                            return $image->blur(50);
                      })
                    ->setDisk('public')
                    ->setDirectory('uploadedfiles');
            })
            ->with('files',function(RocketFilesField $field){
                $field->processFileWith(function($filecontents){
                    return $filecontents;
                });
            })
```

### Groups
Groups are used to group inputs in view, edit and add.

Specify `->openGroup($groupName,$label,$description='')`, add the fields and call `closeGroup`. CloseGroup is not necessary of another group is opened.

For instance:

```php
 ->openGroup('about','About the employee')
  ->withViewEditAddOnly(['companyhistory', 'isadmin', 'lastpaid'])
 ->openGroup('filesgroup','Files','Instructions')
```

## Serving the request
The `$request` should be returned with the `->serve($request)' method.

```php
    public function rocketCrudTableDataProvider(Request $request){
        return Fakeperson::rocketDefinition()
            ->listAllRecords()
            ->with(['profilepic','name'])
            ->serve($request);
    }
```

## Event hooks
You can specify a number of event hooks as part of the fluent interface.

### Create
```php
->beforeCreate(function(&$data, &$model){
//$data is an assoc array with the form data
//$model is a newly created, empty instance of the model. The data object will be transferred to the model after running this event hook.
})
->afterCreate(function($model){
//$model is an instance of the model just created
})
```

**Very important**  `beforeCreate` MUST receive the parameters by reference. This is where you should hook into to insert hidden fields. Attach them directly to the model.

### Update
```php
->beforeUpdate(function(&$data, &$model){
//$data is an assoc array with the form data
})
->afterUpdate(function($model,$original_model){
//$model is an instance of the model just created
})
```
**Very important**  `beforeUpdate` MUST receive the `data` parameter by reference.

### Get during view
```php
->afterGet(function($record,$model){
//$record of the record as defined in the manipulation definition
//$model is the full model just selected
})
```
### Delete
```php
->beforeDelete(function($model){
//$model is the model to be deleted
})
->afterDelete(function($id){
//$id is the is of the model just deleted
})
```


# Full Example
```php
 return Fakeperson::rocketDefinition()
            ->listAllRecords()
            ->with(['name','email','company'])
            ->openGroup('about','About the employee')
              ->withViewEditAddOnly(['companyhistory', 'isadmin', 'lastpaid'])
            ->openGroup('filesgroup','Files','Instructions')
            ->with('profilepic',function(RocketImageField $image){
                $image->processImageWith(function(Image $image){
                            return $image->blur(50);
                      })
                    ->setDisk('public')
                    ->setDirectory('uploadedfiles');
            })
            ->with('files',function(RocketFilesField $field){
                $field->processFileWith(function($filecontents){
                    return $filecontents;
                });
            })
            ->beforeUpdate(function($data){
                $data['name'].='!';
                return $data;
            })
            ->serve($request);
```





