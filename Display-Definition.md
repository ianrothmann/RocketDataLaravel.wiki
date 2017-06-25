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
* There are other methods like `setShortLabel`, `setLevelOfDetail(number)`
```php
->addField((new QueryableDisplayField('email','text','Email'))
                ->setIsAggregate(false)
                ->setQueryClause('email')
                ->setOrderClause('email')
                ->canQuery(true)
                ->canOrder(true)
            )

->addField((new QueryableDisplayField('isadmin','boolean','Admin'))
                        ->addFilterListItem(0,'No')
                        ->addFilterListItem(1,'Yes')
            )

->addField((new QueryableDisplayField('fakecompanyid','int','Company'))
                        ->setFilterListQuery(Fakecompany::query(),'fakecompanyid','fakecompanyid','companyname')

            )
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

## Accessors in Models
```php

```




