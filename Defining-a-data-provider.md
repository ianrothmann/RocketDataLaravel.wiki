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

### Fields for specific purposes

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





