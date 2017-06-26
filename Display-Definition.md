# Query

```php
     $query=DB::table('fakeperson')->where('fakepersonid','>',500); //Query builder
     $query=Fakeperson::where('fakepersonid','>',500); //Eloquent builder
     //Construct class
     $def=new DisplayDefinition($query);
```

The query may use `joins` and contain `groupBy` statements too. Any queries are supported.

# Fields
Fields are added using the `addField()` fluent method.
## Query Columns
Any column in a query could be defined as a `QueryableDisplayField` with `$fieldName, $dataType, $label`.
* `setIsAggregate` controls whether the query filter clause is `where` or `having` default `false`
* `setQueryClause` and `setRawQueryClause` controls the expression used for filtering in `where` or `having`. For example, if `concat(name,' ',surname)` is selected, it must be defined as the query clause. It defaults to the field name. `setRawQueryClause` is used for raw statements (like the concat example). it is wrapped in `DB::raw`.
* `setOrderClause` or `setRawOrderClause` does the same for the orderBy clause. It defaults to the field name.
* `canQuery` and `canOrder` defines whether these operations are possible.
* `addFilterListItem`  adds the values to a filter list, useful for `enum` or `boolean` data types.  **Please note it currently does not replace the value during selection. This must be done client side.**
* setFilterListQuery populates the FilterList from a query. It takes `$filterListQueryLocalKey, $filterListQueryPrimaryKey, $filterListQueryDescriptor` additional params.
* `setQueryOperators` to define which query operations are possible. There is a list of constants in `FieldFilter` to use. By default it will use the `[0]` array item, but you can also specify `setDefaultQueryOperator`.
* There are other methods like `setShortLabel`, `setLevelOfDetail(number)`
```php
->addField((new QueryableDisplayField('email','text','Email'))
                ->setIsAggregate(false)
                ->setQueryClause('email')
                ->setOrderClause('email')
                ->canQuery(true)
                ->canOrder(true)
                ->setQueryOperators([FieldFilter::CONTAINS,FieldFilter::STARTSWITH])
                ->setDefaultQueryOperator(FieldFilter::STARTSWITH)
            )

->addField((new QueryableDisplayField('isadmin','boolean','Admin'))
                        ->addFilterListItem(0,'No')
                        ->addFilterListItem(1,'Yes')
            )

->addField((new QueryableDisplayField('fakecompanyid','int','Company'))
                        ->setFilterListQuery(Fakecompany::query(),'fakecompanyid','fakecompanyid','companyname')

            )
```
#### Field filters
```php
    const EQ='eq';
    const GT='gt';
    const GTE='gte';
    const LT='lt';
    const LTE='lte';
    const CONTAINS='contains';
    const STARTSWITH='startswith';
    const ENDSWITH='endswith';
    const BEFORE='lt';
    const AFTER='gt';
    const IN='IN';
```

## Model Attributes
`ModelDisplayField` extends `QueryableDisplayField` and is mainly used where the Query type is an Eloquent Builder.

```php
->addField((new ModelDisplayField('email','text','Email'))
                ->setOrderClause('email')
                ->canQuery(true)
                ->canOrder(true)
            )
```
## Model Relationships
`ModelDisplayField` can also include relations as columns. Any relations are supported. They will be queried appropriately too. Specify `addRelationship`.

```php
->addField(
                (new ModelDisplayField('companyname','text','Company name'))
                        ->addRelationship('company')
                        ->setFilterListQuery(Fakecompany::query(),'fakecompanyid','fakecompanyid','companyname')
            )
```
* **Please note that `orderBy` is not possible for these relationship column types** 
* Also, for very large record sets it would be better to use `join` and specify them manually as `QueryableDisplayField`. * The display itself should be handled client side (aggregation etc.)

You can also specify relationships within relationships, but calling `addRelationship` multiple times on the `ModelDisplayField`

```php
        $query=Fakecompany::where('fakecompanyid','>',50);
        $def=new DisplayDefinition($query);
        $def->addField((new QueryableDisplayField('companyname','text','Name')))
            ->addField(
                (new ModelDisplayField('name','text','Chairman name'))
                    ->addRelationship('chairman')
             )
            ->addField(
                (new ModelDisplayField('originalfilename','text','Chairman Pic'))
                    ->addRelationship('chairman')
                    ->addRelationship('profilepic')
             )
```

## Accessors in Models
If you have an accessor in your model:

```php
public $appends=['namewithemail']; 
public function getNamewithemailAttribute(){
        return $this->name.' '.$this->email;
 }
```
You can specify it as a `QueryableDisplayField`, just be sure to specify a query clause to make where statements work. For instance `->setRawQueryClause('concat(name," ",email)')`. If it is a complex accessor, just set `->canQuery(false)` on the field.


# Value modifier closure
Specify a function that gets called on each record after the data is selected.
```php
->setValueModifierClosure(function($record){
                $record->name.='!';
                return $record;
            });
```

# Page size options
```php
->setPageSizeOptions([20,50,100],50);
```

`$pageSizeOptions,$defaultPageSize`

# Example

```php
$def=new DisplayDefinition($query);
        
        $def->addField(new QueryableDisplayField('name','text','Name'))
            ->addField((new QueryableDisplayField('isadmin','boolean','Admin'))
                        ->addFilterListItem(0,'No')
                        ->addFilterListItem(1,'Yes')


            )
            ->addField((new ModelDisplayField('email','text','Email'))
                        ->setOrderClause('email')
            )
            ->addField(
                (new ModelDisplayField('companyname','text','Company name'))
                        ->addRelationship('company')
                        ->setFilterListQuery(Fakecompany::query(),'fakecompanyid','fakecompanyid','companyname')
            )->setValueModifierClosure(function($record){
                $record->name.='!';
                return $record;
            });
            return $def;
```

results in

```json
{
    "pageSizeOptions": [
        20,
        50,
        100
    ],
    "fields": {
        "name": {
            "isAggregate": false,
            "queryClause": "name",
            "isQueryClauseRaw": false,
            "canQuery": true,
            "queryOperators": [],
            "defaultQueryOperator": null,
            "orderClause": "name",
            "isOrderClauseRaw": false,
            "canOrder": true,
            "filterList": [],
            "filterListQuery": null,
            "filterListQueryLocalKey": null,
            "filterListQueryPrimaryKey": null,
            "filterListQueryDescriptor": null,
            "fieldId": "name",
            "fieldAccessPath": [
                "name"
            ],
            "levelOfDetail": 1,
            "width": 50,
            "fieldName": "name",
            "dataType": "text",
            "label": "Name",
            "shortLabel": null
        },
        "isadmin": {
            "isAggregate": false,
            "queryClause": "isadmin",
            "isQueryClauseRaw": false,
            "canQuery": true,
            "queryOperators": [],
            "defaultQueryOperator": null,
            "orderClause": "isadmin",
            "isOrderClauseRaw": false,
            "canOrder": true,
            "filterList": [
                {
                    "value": 0,
                    "text": "No"
                },
                {
                    "value": 1,
                    "text": "Yes"
                }
            ],
            "filterListQuery": null,
            "filterListQueryLocalKey": null,
            "filterListQueryPrimaryKey": null,
            "filterListQueryDescriptor": null,
            "fieldId": "isadmin",
            "fieldAccessPath": [
                "isadmin"
            ],
            "levelOfDetail": 1,
            "width": 50,
            "fieldName": "isadmin",
            "dataType": "boolean",
            "label": "Admin",
            "shortLabel": null
        },
        "email": {
            "relationalQuery": false,
            "relationshipNames": [],
            "isAccessorField": false,
            "isAggregate": false,
            "queryClause": "email",
            "isQueryClauseRaw": false,
            "canQuery": true,
            "queryOperators": [],
            "defaultQueryOperator": null,
            "orderClause": "email",
            "isOrderClauseRaw": false,
            "canOrder": true,
            "filterList": [],
            "filterListQuery": null,
            "filterListQueryLocalKey": null,
            "filterListQueryPrimaryKey": null,
            "filterListQueryDescriptor": null,
            "fieldId": "email",
            "fieldAccessPath": [
                "email"
            ],
            "levelOfDetail": 1,
            "width": 50,
            "fieldName": "email",
            "dataType": "text",
            "label": "Email",
            "shortLabel": null
        },
        "company.companyname": {
            "relationalQuery": true,
            "relationshipNames": [
                "company"
            ],
            "isAccessorField": false,
            "isAggregate": false,
            "queryClause": "companyname",
            "isQueryClauseRaw": false,
            "canQuery": true,
            "queryOperators": [],
            "defaultQueryOperator": null,
            "orderClause": "companyname",
            "isOrderClauseRaw": false,
            "canOrder": false,
            "filterList": [
                {
                    "fakecompanyid": 1,
                    "companyname": "Hane and Sons",
                    "contractmonths": 20
                },
                {
                    "fakecompanyid": 2,
                    "companyname": "Osinski Group",
                    "contractmonths": 12
                },
                {
                    "fakecompanyid": 3,
                    "companyname": "Turner, Huels and Koelpin",
                    "contractmonths": 29
                }
            ],
            "filterListQuery": {},
            "filterListQueryLocalKey": "fakecompanyid",
            "filterListQueryPrimaryKey": "fakecompanyid",
            "filterListQueryDescriptor": "companyname",
            "fieldId": "company.companyname",
            "fieldAccessPath": [
                "company",
                "companyname"
            ],
            "levelOfDetail": 1,
            "width": 50,
            "fieldName": "companyname",
            "dataType": "text",
            "label": "Company name",
            "shortLabel": null
        }
    }
}

```




